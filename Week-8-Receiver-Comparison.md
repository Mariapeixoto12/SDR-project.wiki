# Week 8 - Receiver Performance Comparison

## Objetivo

Comparar o desempenho das versões Upgraded, Optimized e Final do recetor, avaliando a taxa de processamento e a fiabilidade da descodificação em condições controladas.

## Circuitos utilizados

Utilizámos a gravação BPSK da Week 5 para comparar os três circuitos disponíveis no GitHub.

Em cada caso, substituímos a entrada do Pluto por um File Source, mantendo a cadeia de receção do circuito correspondente.

| Circuito | Implementação da autocorrelação |
|---|---|
| Upgraded | Soma com filtros FIR e normalização com a potência de uma janela. |
| Optimized | Soma com blocos Moving Average e normalização com a média geométrica da potência de duas janelas. |
| Final | Soma com filtros FIR e normalização com a média geométrica da potência de duas janelas. |

- [Circuito Upgraded](https://github.com/Mariapeixoto12/SDR-project/blob/main/week8/upgraded/week8_upgrated.grc)
- [Circuito Optimized](https://github.com/Mariapeixoto12/SDR-project/blob/main/week8/optimized/week8_optimized.grc)
- [Circuito Final](https://github.com/Mariapeixoto12/SDR-project/blob/main/final_version/week8_final_pluto.grc)
- [Gravação de referência da Week 5](https://github.com/Mariapeixoto12/SDR-project/blob/main/week5/week5_referencia.bin)

## Metodologia experimental

Repetimos as 48 128 amostras da gravação 288 vezes, obtendo um total de 13 860 864 amostras por execução.

Os parâmetros comuns aos três circuitos foram:

| Parâmetro | Valor |
|---|---|
| Modulação | BPSK |
| Equalizador | LS |
| NWin | 48 amostras |
| Threshold | 0,8 |
| Min Plateau | 16 amostras |
| Número de execuções por circuito | 5 |
| Amostras por execução | 13 860 864 |

Desativámos os gráficos, a impressão no terminal e a escrita de estatísticas em CSV durante a medição.

Utilizámos um contador comum para contabilizar as tramas à saída do WiFi Decode MAC. O tempo de execução inclui a leitura do ficheiro.

Realizámos cinco execuções por circuito, alternando a ordem dos ensaios.

## Resultados experimentais

| Recetor | Tramas válidas por execução | Tempo mediano | Taxa mediana |
|---|---:|---:|---:|
| Upgraded | 6 624 | 0,889 s | 15,60 MS/s |
| Optimized | 4 082–4 208 | 0,953 s | 14,54 MS/s |
| Final | 6 624 | 0,842 s | 16,46 MS/s |

[Consultar o CSV das 15 execuções](https://github.com/Mariapeixoto12/SDR-project/blob/main/week8/comparacao/comparacao_week8.csv)

## Análise dos resultados

Para esta gravação, o recetor Final recuperou as mesmas 6 624 tramas que o Upgraded em todas as repetições, apresentando a maior taxa mediana de processamento.

O recetor Optimized recuperou menos tramas e apresentou uma variação no número de tramas válidas entre execuções.

A versão Final permitiu manter a normalização simétrica da autocorrelação, recuperando a fiabilidade da descodificação observada na versão Upgraded.

Este ensaio avalia o desempenho da cadeia de receção alimentada por ficheiro. O desempenho com o ADALM-Pluto depende também das limitações da aquisição das amostras e do tráfego presente no canal.

## Conclusão

Nas condições experimentais consideradas, o recetor Final apresentou os melhores resultados em termos de taxa de processamento, mantendo o número de tramas válidas obtido com o recetor Upgraded.

A validação do recetor Final com sinais Wi-Fi reais encontra-se disponível em:

- [Receção de sinais Wi-Fi reais](Final-Receiver-WiFi-Reception)
- [Validação com Wireshark](Final-Receiver-Wireshark)