# UART

Émetteur et récepteur UART reliés en boucle locale. Le design est dans
`uart.sv` et le testbench UVM dans `uart_tb.sv`.

## Test lancé

`rand_baud_len8` envoie une trame de 8 bits avec débit aléatoire, sans parité
et un bit de stop. Le scoreboard compare la donnée reçue à celle envoyée.

D'autres séquences sont définies pour varier la longueur, la parité, le nombre
de bits de stop et le débit, mais elles ne sont pas lancées par le test courant.

## Simulation

Compiler `uart.sv` et `uart_tb.sv` avec UVM 1.2. Top : `tb`.
