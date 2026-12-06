
## Objetivo

Comparar o desempenho das diferentes versões do recetor, avaliando a taxa de processamento, a estabilidade numérica da autocorrelação e a fiabilidade da descodificação em condições controladas.

## Circuitos utilizados

Utilizámos a gravação BPSK da Week 5, substituindo a entrada do ADALM-Pluto por um File Source e mantendo a cadeia de receção de cada circuito.

| Recetor | Implementação da autocorrelação |
|---|---|
| Upgraded | Filtros FIR e normalização com a potência de uma janela. |
| Optimized | Blocos Moving Average e normalização com a média geométrica da potência de duas janelas. |
| Final | Filtros FIR e normalização com a média geométrica da potência de duas janelas. |

- [Circuito Upgraded](https://github.com/Mariapeixoto12/SDR-project/blob/main/week8/upgraded/week8_upgrated.grc)
- [Circuito Optimized](https://github.com/Mariapeixoto12/SDR-project/blob/main/week8/optimized/week8_optimized.grc)
- [Circuito Final](https://github.com/Mariapeixoto12/SDR-project/blob/main/final_version/week8_final_pluto.grc)
- [Variante experimental com filtros FIR](https://github.com/Mariapeixoto12/SDR-project/blob/main/week8/comparacao/week8_estavel.grc)
- [Gravação de referência da Week 5](https://github.com/Mariapeixoto12/SDR-project/blob/main/week5/week5_referencia.bin)

## Metodologia experimental

Repetimos as 48 128 amostras da gravação de referência 288 vezes, obtendo um total de 13 860 864 amostras por execução.

| Parâmetro | Valor |
|---|---|
| Modulação | BPSK |
| Equalizador | LS |
| NWin | 48 amostras |
| Threshold | 0,8 |
| Min Plateau | 16 amostras na comparação final |
| Número de execuções por circuito | 5 |
| Amostras por execução | 13 860 864 |

Durante as medições, desativámos os blocos de visualização, a impressão no terminal e a exportação de estatísticas para CSV. O Throttle foi também desativado no ensaio preliminar.

A contagem das tramas válidas foi realizada à saída do WiFi Decode MAC e o tempo medido inclui a leitura do ficheiro.

## 1. Comparação preliminar

Inicialmente, comparámos o recetor original, a versão com médias móveis e uma variante experimental com filtros FIR.

- [Recetor original](https://github.com/Mariapeixoto12/SDR-project/blob/e576e1b09d246b18ff05defec21c5418f34e807e/week8/week8_original.grc)
- [Recetor otimizado](https://github.com/Mariapeixoto12/SDR-project/blob/e576e1b09d246b18ff05defec21c5418f34e807e/week8/week8_optimized.grc)

| Recetor | Tramas válidas por execução | Tempo mediano | Taxa mediana |
|---|---:|---:|---:|
| Original | 6 624 | 0,933 s | 14,85 MS/s |
| Optimized — Moving Average | 4 078–4 279 | 1,059 s | 13,09 MS/s |
| Variante — FIR | 6 624 | 1,063 s | 13,05 MS/s |

Todas as tramas recuperadas continham a mensagem `xxxxxxxxxx`.

A variante com filtros FIR recuperou o mesmo número de tramas que o recetor original, embora não tenha apresentado uma melhoria da taxa de processamento neste ensaio.

### Estabilidade numérica da autocorrelação

Na versão Optimized, a normalização da autocorrelação considera a potência de duas janelas de amostras.

Embora as somas de potência sejam teoricamente não negativas, os blocos Moving Average atualizam a soma adicionando a nova amostra e subtraindo a amostra que sai da janela.

Observámos que a acumulação de erros de arredondamento originava valores ligeiramente negativos nas regiões de baixa potência. A utilização destes valores na normalização podia conduzir ao cálculo da raiz quadrada de um valor negativo, originando valores indefinidos (NaN).

Numa passagem pela gravação, observámos uma soma de potência mínima de aproximadamente −4,3 × 10⁻⁵.

| Parâmetro | Moving Average | FIR |
|---|---:|---:|
| Valores indefinidos (NaN) | 343 | 0 |
| Etiquetas `wifi_start` | 33 | 24 |

Com os filtros FIR, foram descodificadas 23 tramas válidas.

A utilização de filtros FIR com coeficientes unitários permite calcular diretamente a soma de cada janela, evitando a acumulação de erros associada à atualização recursiva.

Estes resultados justificaram a integração dos filtros FIR na versão final, mantendo a normalização simétrica da autocorrelação.

### Reprodução do ensaio

Na [variante experimental](https://github.com/Mariapeixoto12/SDR-project/blob/main/week8/comparacao/week8_estavel.grc), desativar o PlutoSDR Source e ativar o File Source e o Throttle.

Com o equalizador LMS configurado no circuito, foram contabilizadas 23 tramas BPSK.

Também é possível utilizar a [gravação de referência com 10 tramas 64-QAM](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/64qam_referencia.bin).

## 2. Comparação final dos recetores

Após a integração dos filtros FIR na versão final, realizámos uma nova comparação entre as versões Upgraded, Optimized e Final.

Efetuámos cinco execuções por circuito, alternando a ordem dos ensaios e utilizando a mesma gravação de referência.

| Recetor | Tramas válidas por execução | Tempo mediano | Taxa mediana |
|---|---:|---:|---:|
| Upgraded | 6 624 | 0,889 s | 15,60 MS/s |
| Optimized | 4 082–4 208 | 0,953 s | 14,54 MS/s |
| Final | 6 624 | 0,842 s | 16,46 MS/s |

[Consultar o CSV das 15 execuções](https://github.com/Mariapeixoto12/SDR-project/blob/main/week8/comparacao/comparacao_week8.csv)

### Análise dos resultados

O recetor Final recuperou as mesmas 6 624 tramas que o Upgraded em todas as repetições, apresentando a maior taxa mediana de processamento neste ensaio.

Relativamente à versão Upgraded, a taxa mediana aumentou aproximadamente 5,5%. Relativamente à versão Optimized, o aumento foi de aproximadamente 13,2%.

A versão Optimized recuperou menos tramas e apresentou uma variação no número de tramas válidas entre execuções.

A versão Final permitiu manter a normalização simétrica da autocorrelação, recuperando a fiabilidade da descodificação observada na versão Upgraded.

Estes resultados dizem respeito à cadeia de receção alimentada por ficheiro e não representam diretamente o desempenho com o ADALM-Pluto.

## 3. Validação preliminar com Wireshark

Na variante experimental com filtros FIR, introduzimos um ramo opcional Socket PDU, ligado à saída do WiFi Decode MAC, para encaminhar as tramas descodificadas por UDP para o endereço `127.0.0.1:5555`.

Num teste com a gravação de referência 64-QAM, foram entregues as dez tramas esperadas num socket local.

Posteriormente, realizámos um ensaio com sinais Wi-Fi reais, utilizando o ADALM-Pluto ligado por USB no canal 6.

![Wireshark em captura ativa](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/week8/comparacao/wireshark_pluto_direto.png)

*Figura 1 - Visualização em tempo real das tramas descodificadas através do Wireshark.*

| Parâmetro | Resultado |
|---|---:|
| Frequência central | 2437 MHz |
| Sample Rate configurado | 20 MS/s |
| Equalizador | LS |
| Tempo de execução | 45,5 s |
| Tramas MAC válidas | 3 718 |
| Tramas de controlo recebidas pelo Wireshark | 2 976 |
| Amostras recebidas pelo circuito | 223,1 milhões |
| Taxa média efetiva de aquisição | 4,9 MS/s |

A Figura 1 foi obtida durante a execução, quando o Wireshark apresentava 916 tramas.

Apesar de o ADALM-Pluto estar configurado para 20 MS/s, a taxa média efetiva foi de aproximadamente 4,9 MS/s, tendo sido observados overflows.

Como o número total de tramas transmitidas pelo ar era desconhecido, não foi possível calcular o PDR deste ensaio.

### Configuração do Wireshark

1. Identificar o URI USB através do comando `iio_info -s`.
2. Configurar a frequência central no PlutoSDR Source e no WiFi Frame Equalizer.
3. Ativar o bloco Socket PDU.
4. No Wireshark, selecionar UDP Listener remote capture.
5. Configurar a porta `5555` e selecionar `wlan_withoutfcs` como Payload type, uma vez que o Decode MAC já removeu o FCS.
6. Iniciar a captura no Wireshark e executar o circuito (F6).
7. Expandir o cabeçalho IEEE 802.11 de uma das tramas recebidas.

[Manual do UDP Listener do Wireshark](https://www.wireshark.org/docs/man-pages/udpdump.html)

Este ensaio corresponde à validação preliminar da variante experimental e não à validação da configuração final do recetor.

## Conclusão

A comparação experimental permitiu identificar problemas de estabilidade numérica associados aos blocos Moving Average e justificar a sua substituição por filtros FIR.

Na comparação final, conseguimos recuperar a fiabilidade da descodificação da versão Upgraded, mantendo a normalização simétrica da autocorrelação e obtendo a maior taxa mediana de processamento nas condições testadas.

Validámos ainda o encaminhamento das tramas descodificadas para o Wireshark, embora tenham sido observadas limitações na aquisição de amostras através do ADALM-Pluto.

## Documentação complementar

- [Ficheiros da comparação experimental](https://github.com/Mariapeixoto12/SDR-project/tree/main/week8/comparacao)
- [Packet Delivery Ratio](Packet-Delivery-Ratio)
- [Implementação do recetor final](Final-Receiver-Implementation)
- [Receção de sinais Wi-Fi reais](Final-Receiver-WiFi-Reception)
- [Validação final com Wireshark](Final-Receiver-Wireshark)

## Referências

- [An IEEE 802.11a/g/p OFDM Receiver for GNU Radio - Bloessl et al.](https://doi.org/10.1145/2491246.2491248)
- [gr-ieee802-11](https://github.com/bastibl/gr-ieee802-11)