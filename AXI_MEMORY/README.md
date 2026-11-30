# Mémoire AXI

Mémoire esclave AXI de 128 octets, avec rafales FIXED, INCR et WRAP.
Le design et le testbench UVM sont dans `AXI_mem.sv` et `AXI_mem_tb.sv`.

## Tests lancés

- `rst_dut` : applique le reset.
- `valid_wrrd_fixed`, `valid_wrrd_incr`, `valid_wrrd_wrap` : écrivent puis
  relisent des rafales pour vérifier les trois modes d'adressage.
- `err_wrrd_fix` : teste une adresse invalide et la réponse d'erreur attendue.

## Simulation

Compiler `AXI_mem.sv` et `AXI_mem_tb.sv` avec UVM 1.2. Top : `tb`.
