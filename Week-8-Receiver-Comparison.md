# Comparação dos recetores da Week 8

Usámos a gravação BPSK da Week 5 para comparar os três circuitos disponíveis no GitHub. Em cada caso, usámos um File Source em lugar da entrada do Pluto e mantivemos a cadeia de receção do circuito indicado.

| Circuito | O que muda na autocorrelação |
|---|---|
| Upgraded | Soma com filtros FIR e normaliza com a potência de uma janela. |
| Optimized | Soma com blocos Moving Average e normaliza com a média geométrica da potência de duas janelas. |
| Final | Soma com filtros FIR e usa a normalização com as duas janelas. |

[Circuito Upgraded](https://github.com/Mariapeixoto12/SDR-project/blob/main/week8/upgraded/week8_upgrated.grc) · [Circuito Optimized](https://github.com/Mariapeixoto12/SDR-project/blob/main/week8/optimized/week8_optimized.grc) · [Circuito final](https://github.com/Mariapeixoto12/SDR-project/blob/main/final_version/week8_final_pluto.grc) · [Gravação da Week 5](https://github.com/Mariapeixoto12/SDR-project/blob/main/week5/week5_referencia.bin)

Repetimos as 48 128 amostras 288 vezes, num total de 13 860 864 amostras por execução. Usámos o mesmo equalizador LS, janela de 48 amostras, limiar de 0,8 e patamar mínimo de 16. Desligámos os gráficos, a impressão e a escrita de estatísticas em CSV durante a medição. O contador comum contou as tramas à saída do WiFi Decode MAC e o tempo inclui a leitura do ficheiro. Fizemos cinco execuções por circuito, alternando a ordem.

| Recetor | Tramas válidas por execução | Tempo mediano | Taxa mediana |
|---|---:|---:|---:|
| Upgraded | 6 624 | 0,889 s | 15,60 MS/s |
| Optimized | 4 082–4 208 | 0,953 s | 14,54 MS/s |
| Final | 6 624 | 0,842 s | 16,46 MS/s |

Para esta gravação, o recetor final recuperou as mesmas 6 624 tramas que o Upgraded em todas as repetições, com a taxa mediana mais alta. O Optimized recuperou menos tramas e a sua contagem variou entre execuções. Este ensaio mede a cadeia alimentada por ficheiro. O desempenho com o Pluto depende também da aquisição e do tráfego presente no canal. [CSV das 15 execuções](https://github.com/Mariapeixoto12/SDR-project/blob/main/week8/comparacao/comparacao_week8.csv) · [Ensaio em direto com o recetor final](Final-Receiver-Results#receção-em-direto-no-wireshark)
