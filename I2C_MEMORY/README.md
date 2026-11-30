# Mémoire I2C

Le design `SPI_mem_natif.sv` expose une mémoire de 128 octets pilotée par un
maître I2C intégré. Son testbench UVM est `SPI_mem_natif_tb.sv`.

## Tests lancés

- `reset_dut` : réinitialise le design.
- `write_data` : écrit 15 valeurs.
- `read_data` : relit les valeurs écrites et les compare au modèle de référence.

Les adresses utilisées sont limitées à 0–10. Le test pilote l'interface
parallèle du design, pas les lignes I2C directement.

## Simulation

Compiler `SPI_mem_natif.sv` et `SPI_mem_natif_tb.sv` avec UVM 1.2. Top : `tb`.
