Vérification UVM d'un UART

Vérification fonctionnelle d'un UART (Universal Asynchronous Receiver/Transmitter) écrit en SystemVerilog. L'émetteur est relié directement au récepteur (boucle locale) : chaque donnée envoyée doit être reçue à l'identique.

Le design
Fonctionnalités
Paramètre	Valeurs possibles
Débit (baud)	4800, 9600, 14400, 19200, 38400, 57600, 115200, 128000
Bits de données	5, 6, 7 ou 8
Parité	désactivée, paire ou impaire
Bits de stop	1 ou 2
Format d'une trame
repos  start   D0 D1 ... Dn   [parité]   stop  [stop2]   repos
  1      0     données (LSB d'abord)       1      1        1
Architecture
                 ┌──────────────── uart_top ────────────────┐
                 │                                           │
  clk, baud ───► │  clk_gen ──► tx_clk ──► uart_tx ──┐       │
                 │     │                              │ tx_rx │
                 │     └──────► rx_clk ──► uart_rx ◄──┘       │
                 │                            │               │
                 └────────────────────────────┼───────────────┘
                                              ▼
                                      rx_out, rx_done
Module	Rôle
clk_gen	Génère tx_clk (1 × baud) et rx_clk (16 × baud) à partir de l'horloge système
uart_tx	Machine à états d'émission : start, données, parité, stop
uart_rx	Machine à états de réception avec suréchantillonnage ×16 et échantillonnage au milieu du bit
uart_top	Relie l'émetteur au récepteur
uart_if	Interface regroupant tous les signaux pour le testbench
L'environnement de vérification
Composants UVM
Composant	Rôle
uart_config	Configure l'agent en mode actif ou passif
transaction	Une trame UART : données, débit, longueur, parité, stop, résultat reçu
Séquences	Génèrent des trames selon différents scénarios (voir ci-dessous)
driver	Fait le reset, applique la configuration et la donnée, puis attend la fin de la trame
mon	Capture tx_data à la fin de l'émission et rx_out à la fin de la réception
sco	Compare la donnée envoyée à la donnée reçue
agent, env, test	Assemblent l'environnement et lancent les séquences
Scénarios de test
Séquence	Longueur	Parité	Stop	Débit
rand_baud	8	oui (type aléatoire)	1	fixe
rand_baud_with_stop	8	oui (type aléatoire)	2	aléatoire
rand_baud_len5p … len8p	5 à 8	oui	1	aléatoire
rand_baud_len5 … len8	5 à 8	non	1	aléatoire
Organisation des fichiers
uart/
├── README.md
├── rtl/
│   └── uart.sv       ← clk_gen, uart_tx, uart_rx, uart_top, uart_if
└── tb/
    └── uart_tb.sv    ← testbench UVM complet + module tb
Lancer la simulation
Compiler rtl/uart.sv puis tb/uart_tb.sv avec UVM 1.2.
Module top : tb.
Choisir la séquence lancée dans la run_phase de la classe test.

Sur EDA Playground : coller le design dans design.sv, le testbench dans testbench.sv, sélectionner UVM 1.2 et un simulateur compatible.

Résultats

(À compléter : extrait du log, capture des chronogrammes, nombre de tests réussis.)

UVM_INFO ... [SCO] Test Passed
Points identifiés pendant la vérification

(À adapter selon ce que tu as corrigé ou non.)

rx_max / tx_max pilotés par plusieurs blocs always (non synthétisable)
Latches involontaires dans les blocs combinatoires des FSM
Erreur de parité effacée par la vérification du bit de stop (rx_err jamais visible)
tx_err jamais activé
Parité calculée sur 8 bits en réception, même pour des longueurs inférieures
Les FSM TX/RX ne voient pas le reset (tx_clk / rx_clk bloqués pendant le reset)