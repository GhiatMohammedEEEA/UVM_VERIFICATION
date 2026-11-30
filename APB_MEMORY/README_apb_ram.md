# RAM APB

RAM esclave APB de 32 mots × 32 bits. Le testbench UVM est dans
`APB_ram_tb.sv` et le design dans `APB_ram.sv`.

## Tests

Le test lancé par défaut, `writeb_readb`, écrit puis relit des données pour
vérifier leur conservation. D'autres séquences sont définies pour les
lectures et écritures simples, les accès invalides (`pslverr`) et le reset,
mais ne sont pas lancées par le test courant.

## Simulation

Compiler `APB_ram.sv` et `APB_ram_tb.sv` avec UVM 1.2. Top : `tb`.
