# Système SPI

`SPI_mem_tb.sv` contient le contrôleur maître, la mémoire esclave et le module
`top`. Le fichier `SPI_mem.sv` est vide ; aucun testbench n'est actuellement
présent.

## Tests

Aucun test automatisé n'est disponible dans ce dossier. Un test devra vérifier
les lectures, les écritures, le reset et le signal d'erreur des adresses hors
plage.
