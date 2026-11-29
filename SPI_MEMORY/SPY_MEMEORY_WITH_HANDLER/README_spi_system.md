# Vérification UVM d'un système SPI (contrôleur + mémoire)

Vérification fonctionnelle d'un **système SPI complet** écrit en SystemVerilog : un **contrôleur SPI maître** relié à une **mémoire SPI esclave**. Le testbench pilote le système par son **interface parallèle** (adresse, donnée, lecture/écriture). La conversion en bits série est faite par le contrôleur, à l'intérieur du DUT.

> Ce projet vérifie le système **vu de l'utilisateur**. La version qui vérifie la mémoire esclave seule, au niveau des fils SPI, se trouve dans [`spi_mem`](../spi_mem).

---

## Le design

### Architecture

```
             ┌──────────────────────── top ─────────────────────────┐
             │                                                       │
 wr, addr ──►│   ┌────────────┐   cs, miso    ┌──────────────┐       │
 din     ──► │   │ contrôleur │──────────────►│   mémoire    │       │
             │   │ SPI maître │◄──────────────│ SPI esclave  │       │
 dout    ◄── │   └────────────┘  mosi, ready  │  (32 × 8 bits)│       │
 done,err◄── │                               └──────────────┘       │
             └───────────────────────────────────────────────────────┘
```

### Interface

| Signal | Direction | Rôle |
|---|---|---|
| `clk`, `rst` | entrée | horloge et reset synchrone actif à 1 |
| `wr` | entrée | 1 = écriture, 0 = lecture |
| `addr[7:0]` | entrée | adresse mémoire |
| `din[7:0]` | entrée | donnée à écrire |
| `dout[7:0]` | sortie | donnée lue |
| `done` | sortie | fin de l'opération |
| `err` | sortie | adresse invalide (> 31) |

### Fonctionnement
- Mémoire de **32 mots de 8 bits** (adresses 0 à 31)
- Une adresse supérieure à 31 lève le signal `err` et l'opération est ignorée

*(À adapter selon le RTL de `top`.)*

---

## L'environnement de vérification

### Composants UVM

| Composant | Rôle |
|---|---|
| `spi_config` | Configure l'agent en mode actif ou passif |
| `transaction` | Une opération : type (lecture, écriture, reset), adresse, donnée, résultat, erreur |
| Séquences | Génèrent les scénarios de test (voir ci-dessous) |
| `driver` | Applique l'adresse, la donnée et `wr`, puis attend `done` |
| `mon` | Capture l'opération terminée (`addr`, `din` ou `dout`, `err`) |
| `sco` | Modèle de référence de la mémoire : enregistre les écritures et vérifie les lectures |
| `agent`, `env`, `test` | Assemblent l'environnement et lancent les séquences |

### Le scoreboard

Le scoreboard contient sa propre copie de la mémoire (`arr[32]`), initialisée à 0 :
- **écriture valide** : `arr[addr] = din`
- **lecture valide** : compare `dout` du DUT avec `arr[addr]`
- **opération en erreur** : signalée, sans modifier le modèle

### Scénarios de test

| Séquence | Opération | Adresses | But |
|---|---|---|---|
| `write_data` | écriture | 0 à 10 | écritures valides |
| `read_data` | lecture | 0 à 10 | lectures valides |
| `writeb_readb` | 10 écritures puis 10 lectures | 0 à 10 | vérifier la relecture des données |
| `write_err` | écriture | > 31 | vérifier la détection d'erreur |
| `read_err` | lecture | > 31 | vérifier la détection d'erreur |
| `reset_dut` | reset | — | vérifier le comportement au reset |

---

## Organisation des fichiers

```
spi_system/
├── README.md
├── rtl/
│   └── spi_top.sv      ← contrôleur + mémoire + top
└── tb/
    └── spi_tb.sv       ← testbench UVM complet + module tb
```

---

## Lancer la simulation

1. Compiler `rtl/spi_top.sv` puis `tb/spi_tb.sv` avec UVM 1.2.
2. Module top : `tb`.
3. Choisir la séquence lancée dans la `run_phase` de la classe `test`.

---

## Résultats

*(À compléter : extrait du log, capture des chronogrammes.)*

```
UVM_INFO ... [SCO] DATA MATCHED : addr:3, rdata:55
```

---

## Points identifiés

- `randc` sur l'adresse n'a pas d'effet : un nouvel objet est créé à chaque transaction
- Dans `writeb_readb`, des lectures tombent sur des adresses jamais écrites
- Le modèle du scoreboard n'est pas remis à 0 lors d'un reset du DUT
- Les échecs sont signalés par `uvm_info` au lieu de `uvm_error`
- Le monitor réutilise le même objet transaction à chaque envoi

---

## Améliorations prévues

- [ ] Utiliser `uvm_error` et ajouter un bilan dans la `report_phase`
- [ ] Remettre le modèle à 0 sur un reset
- [ ] Lire les adresses écrites précédemment dans `writeb_readb`
- [ ] Ajouter des clocking blocks dans l'interface
- [ ] Ajouter la couverture fonctionnelle (opérations × adresses × erreurs)
