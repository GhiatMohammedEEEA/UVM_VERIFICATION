# Vérification UVM de protocoles numériques

Projets de **vérification fonctionnelle** en **SystemVerilog / UVM**. Chaque dossier contient le design (RTL), son testbench UVM et un README.

| Projet | Description |
|---|---|
| [UART](./UART) | Émetteur / récepteur série : débit, longueur, parité et bits de stop configurables |
| [SPI_MEMORY](./SPI_MEMORY) | Mémoire SPI : système complet (contrôleur + mémoire) et mémoire esclave seule |
| [I2C_MEMORY](./I2C_MEMORY) | Mémoire accessible par bus I2C |
| [APB_MEMORY](./APB_MEMORY) | RAM esclave APB avec détection d'adresse invalide |
| [AXI_MEMORY](./AXI_MEMORY) | Slave AXI : rafales FIXED / INCR / WRAP, réponses OKAY / SLVERR / DECERR |

## Architecture commune

```
test → env → agent (sequencer, driver, monitor) + scoreboard
                         │
                     interface ── DUT
```

## Outils

SystemVerilog · UVM 1.2 · EDA Playground (Xcelium, VCS)
