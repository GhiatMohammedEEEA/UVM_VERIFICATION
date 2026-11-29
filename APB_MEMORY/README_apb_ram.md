# Vérification UVM d'une RAM APB

Vérification fonctionnelle d'une **mémoire esclave APB** (AMBA APB) écrite en SystemVerilog, avec un environnement UVM.

---

## Le design

- Mémoire de **32 mots de 32 bits**
- Reset synchrone **actif à 0** (`presetn`), qui remet la mémoire à 0
- `pready` passe à 1 pendant un cycle à la fin de chaque accès
- Une adresse **supérieure à 31** déclenche `pslverr`

### Interface

| Signal | Direction | Rôle |
|---|---|---|
| `pclk`, `presetn` | entrée | horloge et reset |
| `psel` | entrée | sélection de l'esclave |
| `penable` | entrée | phase d'accès |
| `pwrite` | entrée | 1 = écriture, 0 = lecture |
| `paddr[31:0]` | entrée | adresse |
| `pwdata[31:0]` | entrée | donnée à écrire |
| `prdata[31:0]` | sortie | donnée lue |
| `pready` | sortie | fin du transfert |
| `pslverr` | sortie | erreur (adresse invalide) |

### Transfert APB

```
         SETUP              ACCESS
pclk   _|‾|_|‾|_|‾|_|‾|_|‾|_
psel   __|‾‾‾‾‾‾‾‾‾‾‾‾‾‾|____
penable ______|‾‾‾‾‾‾‾‾‾|____
paddr  ==X  adresse     X====
pready ___________|‾‾|_______
```

---

## L'environnement de vérification

| Composant | Rôle |
|---|---|
| `transaction` | Une opération APB : type, `PADDR`, `PWDATA`, `PRDATA`, `PSLVERR` |
| `driver` | Génère les phases SETUP puis ACCESS, attend la fin de `pready` |
| `mon` | Capture l'adresse, la donnée et `pslverr` à la fin de chaque transfert |
| `sco` | Modèle de référence de la mémoire : enregistre les écritures, vérifie les lectures, signale les erreurs |
| `agent`, `env`, `test` | Assemblent l'environnement et lancent les séquences |

### Scénarios de test

| Séquence | Description |
|---|---|
| `write_data` | écritures sur des adresses valides (0 à 31) |
| `read_data` | lectures sur des adresses valides |
| `write_read` | une écriture suivie d'une lecture, répété 15 fois |
| `writeb_readb` | 15 écritures puis 15 lectures |
| `write_err` | écritures sur des adresses invalides (> 31) |
| `read_err` | lectures sur des adresses invalides (> 31) |
| `reset_dut` | reset du DUT |

---

## Organisation des fichiers

```
apb_ram/
├── README.md
├── rtl/
│   └── apb_ram.sv      ← design + interface
└── tb/
    └── apb_ram_tb.sv   ← testbench UVM + module tb
```

## Lancer la simulation

Compiler `rtl/apb_ram.sv` puis `tb/apb_ram_tb.sv` avec UVM 1.2. Module top : `tb`.
