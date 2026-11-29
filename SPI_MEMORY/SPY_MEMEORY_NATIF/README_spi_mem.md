# Vérification UVM d'une mémoire SPI esclave

Vérification fonctionnelle d'une **mémoire SPI esclave** écrite en SystemVerilog, testée **seule, au niveau des fils série**. Ici, il n'y a pas de contrôleur : c'est le **testbench UVM qui joue le rôle du maître SPI**. Le driver sérialise les commandes bit par bit, et le monitor décode la ligne pour reconstruire les transactions.

> La version qui vérifie le système complet (contrôleur + mémoire) par son interface parallèle se trouve dans [`spi_system`](../spi_system).

---

## Le design

### Interface

| Signal | Direction | Rôle |
|---|---|---|
| `clk`, `rst` | entrée | horloge et reset synchrone actif à 1 |
| `cs` | entrée | sélection de l'esclave, active à 0 |
| `miso` | entrée | données série reçues du maître |
| `mosi` | sortie | données série renvoyées au maître |
| `ready` | sortie | la donnée lue va être envoyée |
| `op_done` | sortie | fin de l'opération |

> Les noms `miso` et `mosi` sont inversés par rapport à la convention SPI habituelle : ici, `miso` est l'entrée de l'esclave.

### Mémoire
- **32 mots de 8 bits**
- Un bit par cycle de `clk` (pas d'horloge SPI séparée)

### Protocole

**Écriture**
```
cs = 0 → bit d'opération = 1 → 8 bits d'adresse → 8 bits de donnée → op_done
                                (LSB d'abord)       (LSB d'abord)
```

**Lecture**
```
cs = 0 → bit d'opération = 0 → 8 bits d'adresse → ready → 8 bits de donnée sur mosi → op_done
                                (LSB d'abord)                (LSB d'abord)
```

### Machine à états

```
idle ──(cs=0)──► detect ──(miso=1)──► store ─────────────────────────► idle
                    │
                    └──(miso=0)──► send_addr ──► temp_del ──► send_data ──► idle
```

---

## L'environnement de vérification

### Composants UVM

| Composant | Rôle |
|---|---|
| `spi_config` | Configure l'agent en mode actif ou passif |
| `transaction` | Une opération : type, adresse, donnée écrite ou lue |
| Séquences | Écritures, lectures, écritures puis relectures, reset |
| `driver` | **Maître SPI** : active `cs`, envoie le bit d'opération, l'adresse et la donnée bit par bit, lit `mosi` en lecture |
| `mon` | **Décodeur du protocole** : reconstruit l'opération, l'adresse et la donnée à partir des fils |
| `sco` | Modèle de référence de la mémoire : enregistre les écritures et vérifie les lectures |
| `agent`, `env`, `test` | Assemblent l'environnement et lancent les séquences |

### Séparation des niveaux

```
Séquences / Scoreboard  → niveau transaction : « écrire 55 à l'adresse 3 »
Driver / Monitor        → niveau signaux     : bits sur cs, miso, mosi
```

Les séquences et le scoreboard sont les mêmes que pour la version système. Seuls le driver et le monitor changent, car ce sont eux qui gèrent le protocole SPI.

### Scénarios de test

| Séquence | Opération | Adresses | But |
|---|---|---|---|
| `write_data` | écriture | 0 à 10 | écritures série |
| `read_data` | lecture | 0 à 10 | lectures série |
| `writeb_readb` | 10 écritures puis 10 lectures | 0 à 10 | vérifier la relecture des données |
| `reset_dut` | reset | — | vérifier le comportement au reset |

---

## Organisation des fichiers

```
spi_mem/
├── README.md
├── rtl/
│   └── spi_mem.sv      ← mémoire esclave + interface
└── tb/
    └── spi_mem_tb.sv   ← testbench UVM complet + module tb
```

---

## Lancer la simulation

1. Compiler `rtl/spi_mem.sv` puis `tb/spi_mem_tb.sv` avec UVM 1.2.
2. Module top : `tb`.
3. Choisir la séquence lancée dans la `run_phase` de la classe `test`.

---

## Résultats

*(À compléter : extrait du log, capture des chronogrammes d'une écriture et d'une lecture.)*

```
UVM_INFO ... [MON] DATA WRITE addr:3 data:55
UVM_INFO ... [SCO] DATA MATCHED : addr:3, rdata:55
```

---

## Points identifiés

**Design**
- Adresses sur 8 bits pour seulement 32 cases : une adresse > 31 n'est pas détectée
- Noms `miso` / `mosi` inversés par rapport à la convention

**Testbench**
- `cs` ne remonte jamais à 1 entre deux opérations
- Le monitor se synchronise en comptant les cycles au lieu d'attendre le front descendant de `cs`
- Pas de reset automatique au début de la simulation
- `<=` utilisé sur des variables de classe dans le monitor
- Les échecs sont signalés par `uvm_info` au lieu de `uvm_error`

---

## Améliorations prévues

- [ ] Remonter `cs` à 1 à la fin de chaque opération
- [ ] Synchroniser le monitor sur le front descendant de `cs`
- [ ] Ajouter des clocking blocks dans l'interface
- [ ] Faire un reset au début de chaque test
- [ ] Tester les adresses hors plage (> 31)
- [ ] Ajouter des assertions SVA sur le protocole
- [ ] Ajouter la couverture fonctionnelle
