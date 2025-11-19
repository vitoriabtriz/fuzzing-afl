# Fuzzing com AFL++

Este repositório contém um programa vulnerável escrito em C e instruções para rodar fuzzing usando AFL++.

## Como rodar o fuzzer

1. Instale o AFL++:
   sudo apt install afl++ -y

2. Compile o programa:
   afl-gcc -g -O0 -o vuln_prog program.c

3. Execute o fuzzer:
   AFL_I_DONT_CARE_ABOUT_MISSING_CRASHES=1 afl-fuzz -i inputs -o outputs -- ./vuln_prog @@

Os resultados aparecerão na pasta `outputs/`.
