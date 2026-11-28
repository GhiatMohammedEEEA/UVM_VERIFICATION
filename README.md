Vérification de designs numériques en UVM

Ce dépôt rassemble mes projets de vérification fonctionnelle de blocs numériques écrits en SystemVerilog, avec des testbenches basés sur la méthodologie UVM.

Chaque projet contient le design (RTL), son environnement de vérification UVM et sa propre documentation.

Projets
Projet	Description	Statut
UART	Émetteur/récepteur série asynchrone : débit, longueur des données, parité et bits de stop configurables	✅ Terminé
Mémoire	Mémoire avec lecture et écriture	🔜 À venir
I2C	Bus série maître/esclave à deux fils	🔜 À venir
AHB	Bus AMBA AHB	🔜 À venir

Chaque dossier contient son propre README.md avec les détails du design, de l'architecture du testbench et des scénarios de test.

Méthodologie commune

Tous les projets suivent la même architecture UVM :

                        test
                          │
                         env
                 ┌────────┴────────┐
               agent           scoreboard
        ┌────────┼────────┐        ▲
    sequencer  driver  monitor ────┘
                  │        ▲
                  ▼        │
              ┌──────────────┐
              │  interface   │
              └──────┬───────┘
                     │
                    DUT
Transaction : décrit une opération (une trame, une lecture, une écriture…)
Séquences : génèrent des stimuli dirigés et aléatoires contraints
Driver : applique les transactions sur les signaux du DUT
Monitor : observe l'interface et reconstruit les transactions
Scoreboard : compare le comportement du DUT au comportement attendu
Agent / Env / Test : assemblent et configurent l'ensemble
Structure du dépôt
.
├── README.md          ← ce fichier
├── uart/
│   ├── README.md
│   ├── rtl/           ← design
│   └── tb/            ← testbench UVM
├── memory/
├── i2c/
└── ahb/