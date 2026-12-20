# Filtro FIR em Verilog para o kit DE10-Lite

Filtro FIR de 16 coeficientes para a placa DE10-Lite (FPGA Intel MAX 10), feito na disciplina de Linguagens de Descrição de Hardware. O objetivo da disciplina era tirar o ruído de 60 Hz da rede elétrica de um sinal de áudio amostrado a 48 kHz.

Este repositório tem a parte que fiz, o filtro e o testbench. O leitor do ADC e o acionamento do DAC não são meus e não estão aqui.

## Como funciona

A placa roda a 50 MHz e o áudio chega a 48 kHz, o que dá mais de mil ciclos de clock por amostra. Por isso o filtro faz uma multiplicação por ciclo, com um só somador acumulando o resultado.

1. O sinal `nova_amostra` avisa que chegou um valor do ADC, de 12 bits.
2. O valor entra em `x0` e as 15 amostras anteriores andam uma posição.
3. Em 16 ciclos, cada amostra é multiplicada pelo seu coeficiente e somada.
4. Os bits 27 a 16 da soma vão para `saida`, e `saida_valida` fica em 1 por um ciclo.

## O que falta

- Os coeficientes em `rtl/coeff_pkg.vh` são valores de teste, uma rampa de 100 a 450 e de volta a 100. Eles testam o circuito, mas não eliminam os 60 Hz. Falta calcular os definitivos.
- A saída é lida no mesmo ciclo da última multiplicação e fica sem ela. Na simulação, a resposta ao impulso tem 15 valores, quando deveria ter 16. Falta esperar mais um ciclo antes de copiar a soma.

## Simulação

O testbench aplica um impulso de 2047 e imprime o tempo, a entrada e a saída a cada resultado.

No ModelSim, a partir da raiz do repositório:

```tcl
vlib work
vlog +incdir+rtl rtl/fir_notch.v tb/tb_fir.v
vsim tb_fir
run 12 us
```

No Icarus Verilog:

```bash
iverilog -I rtl -o teste.vvp rtl/fir_notch.v tb/tb_fir.v
vvp teste.vvp
```

O testbench não termina sozinho. No Icarus, pare com Ctrl+C e digite `finish`.

## Arquivos

```
rtl/       filtro e coeficientes
tb/        testbench
quartus/   projeto do Quartus Prime 18.1 (10M50DAF484C6GES)
```

## Autor

João Emiliano Helrighel Freitas ([@JonHelrighel](https://github.com/JonHelrighel))
