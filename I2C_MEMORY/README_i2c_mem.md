# Vérification UVM d'une mémoire I2C

Vérification fonctionnelle d'une **mémoire accessible par un bus I2C**, écrite en SystemVerilog. Le DUT contient à la fois un **maître I2C** et une **mémoire esclave** reliés par les lignes `sda` / `scl`. Le testbench pilote le système par son **interface parallèle** (adresse, donnée, lecture/écriture).

---

## Le design

### Architecture

```
            ┌───────────────────── i2c_mem ─────────────────────┐
 wr     ──► │  ┌─────────────┐     sda, scl     ┌──────────────┐ │
 addr   ──► │  │ maître I2C  │◄────────────────►│  mémoire     │ │
 din    ──► │  │  (state)    │                  │  esclave     │ │
 datard ◄── │  └─────────────┘                  │  (nstate)    │ │
 done   ◄── │                                   │ 128 × 8 bits │ │
            │                                   └──────────────┘ │
            └────────────────────────────────────────────────────┘
```

### Interface

| Signal | Direction | Rôle |
|---|---|---|
| `clk`, `rst` | entrée | horloge et reset synchrone actif à 1 |
| `wr` | entrée | 1 = écriture, 0 = lecture |
| `addr[6:0]` | entrée | adresse mémoire (0 à 127) |
| `din[7:0]` | entrée | donnée à écrire |
| `datard[7:0]` | sortie | donnée lue |
| `done` | sortie | fin de l'opération |

### Déroulement d'une opération

```
START → adresse (7 bits) + bit R/W → ACK → donnée (8 bits) → ACK → fin (done)
```
- **Écriture** : le maître envoie la donnée, l'esclave l'enregistre dans `mem[addr]`.
- **Lecture** : l'esclave renvoie `mem[addr]`, le maître la place sur `datard`.

---

## L'environnement de vérification

| Composant | Rôle |
|---|---|
| `transaction` | Une opération : type, adresse, donnée écrite, donnée lue |
| Séquences | `write_data`, `read_data`, `reset_dut` (15 opérations chacune) |
| `driver` | Applique `wr`, `addr` et `din`, puis attend `done` |
| `mon` | Capture l'adresse et la donnée, puis `datard` à la fin d'une lecture |
| `sco` | Modèle de référence de la mémoire (`arr[128]`) : enregistre les écritures et vérifie les lectures |
| `agent`, `env`, `test` | Le test enchaîne reset → 15 écritures → 15 lectures |

Les adresses sont limitées à **0 – 10** pour que les lectures tombent sur des cases déjà écrites.

---

## Organisation des fichiers

```
i2c_mem/
├── README.md
├── rtl/
│   └── i2c_mem.sv      ← maître + esclave + interface
└── tb/
    └── i2c_mem_tb.sv   ← testbench UVM + module tb
```

## Lancer la simulation

Compiler `rtl/i2c_mem.sv` puis `tb/i2c_mem_tb.sv` avec UVM 1.2. Module top : `tb`.

---

## Résultats

*(À compléter : extrait du log, chronogrammes.)*

---

## Points identifiés

**Design** : modèle I2C simplifié
- `scl` reste à 1 : il n'y a pas de vraie horloge I2C
- `sda` n'est pas en drain ouvert : c'est un simple multiplexeur entre le maître et l'esclave
- Le maître et l'esclave sont dans le même module
- Le maître repart automatiquement de `idle` vers `start` : il enchaîne les opérations sans attendre de demande

**Testbench**
- `randc` sur l'adresse n'a pas d'effet (un nouvel objet est créé à chaque transaction)
- Le monitor réutilise le même objet transaction
- Les échecs sont signalés par `uvm_info` au lieu de `uvm_error`
- Les lignes `sda` / `scl` ne sont pas observées par le testbench

