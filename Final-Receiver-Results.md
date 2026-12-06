## 1. Receção de sinais Wi-Fi reais

Para validar o funcionamento do recetor, realizámos testes de receção de sinais Wi-Fi reais através do ADALM-Pluto.

Inicialmente, utilizámos o equalizador STA, com uma frequência central de 2,412 GHz, correspondente ao canal 1.

| Parâmetro | Primeiro registo | Segundo registo |
|---|---:|---:|
| Tempo decorrido (s) | 5,27 | 10,39 |
| Tramas MAC válidas | 183 | 295 |
| Tramas/s | 34,75 | 28,39 |
| SNR médio (dB) | 24,37 | 24,27 |
| CFO médio (Hz) | -3958,96 | -3779,82 |

Estes valores correspondem a dois registos acumulados da mesma execução.

![Estatísticas do recetor com STA](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/final_version/pluto_receiver_statistics.png)

No segundo registo, foram descodificadas 171 tramas BPSK, 42 QPSK e 82 16-QAM, verificando-se uma predominância de tramas de controlo.

## 2. Seleção dinâmica do equalizador

Para validar a seleção do equalizador durante a execução, realizámos um teste no canal 6 (2,437 GHz), alterando o equalizador de STA para LMS.

Confirmámos que a alteração permitia reiniciar as estatísticas e criar um novo ficheiro CSV sem interromper a execução do recetor.

| Parâmetro | Valor |
|---|---:|
| Equalizador | LMS |
| Tramas MAC válidas | 8 |
| Tempo até à última trama (s) | 7,234 |
| SNR médio (dB) | 23,61 |
| SNR mínimo (dB) | 15,66 |
| SNR máximo (dB) | 30,46 |
| CFO médio (kHz) | 6,01 |
| CFO absoluto médio (kHz) | 8,15 |

![Evolução do SNR](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/final_version/results/plots/receiver_LMS_20261206_155547_120018/snr_evolution.png)

![Evolução do CFO](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/final_version/results/plots/receiver_LMS_20261206_155547_120018/cfo_evolution.png)

Neste teste, foram descodificadas duas tramas BPSK e seis tramas 16-QAM, correspondentes a quatro RTS, três ACK e uma QoS Null.

O objetivo deste teste foi validar a alteração do equalizador durante a execução e não comparar quantitativamente o desempenho do LMS com o STA.

[Resultados e gráficos do teste com LMS](https://github.com/Mariapeixoto12/SDR-project/tree/main/final_version/results/plots/receiver_LMS_20261206_155547_120018)

## 3. Validação após a otimização da sincronização

Após o estudo da descodificação de tramas consecutivas, integrámos no recetor final a redução do Sync Length e do Delay de 320 para 240 amostras.

Para confirmar o funcionamento do recetor após esta alteração, realizámos um novo teste de receção de tráfego Wi-Fi real com o ADALM-Pluto e o equalizador STA.

### Estatísticas obtidas

| Parâmetro | Valor |
|---|---:|
| Sync Length / Delay | 240 amostras |
| Equalizador | STA |
| Tramas MAC válidas | 1196 |
| Tempo até à última trama (s) | 37,812 |
| SNR médio (dB) | 23,11 |
| SNR mínimo (dB) | 2,80 |
| SNR máximo (dB) | 39,88 |
| CFO médio (kHz) | -5,75 |
| CFO absoluto médio (kHz) | 8,61 |

### Evolução do SNR e CFO

![Evolução do SNR](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/final_version/results/plots/receiver_STA_20261206_213510_267249/snr_evolution.png)

![Evolução do CFO](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/final_version/results/plots/receiver_STA_20261206_213510_267249/cfo_evolution.png)

Observámos variações no SNR e no CFO entre as diferentes tramas descodificadas, o que é expectável na receção de tráfego Wi-Fi real.

Estes valores correspondem a estimativas individuais das tramas válidas. O CFO apresentado corresponde ao desvio de frequência estimado e não ao erro residual após a correção.

### Número de tramas válidas

![Número acumulado de tramas válidas](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/final_version/results/plots/receiver_STA_20261206_213510_267249/cumulative_frames.png)

Ao longo da execução, conseguimos descodificar 1196 tramas MAC válidas, confirmando o funcionamento do recetor após a alteração da sincronização.

### Distribuição das modulações

| Modulação | Tramas válidas |
|---|---:|
| BPSK | 117 |
| QPSK | 192 |
| 16-QAM | 887 |
| 64-QAM | 0 |
| **Total** | **1196** |

![Distribuição das modulações](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/final_version/results/plots/receiver_STA_20261206_213510_267249/modulation_distribution.png)

A maioria das tramas descodificadas utilizava modulação 16-QAM.

A ausência de tramas 64-QAM não implica uma incapacidade do recetor para descodificar esta modulação, uma vez que não controlámos as características do tráfego transmitido.

### Distribuição das tramas MAC

| Tipo | Subtipo | Tramas válidas |
|---|---|---:|
| Control | RTS | 436 |
| Control | CTS | 362 |
| Control | Block ACK | 333 |
| Control | ACK | 58 |
| Control | CF-End | 3 |
| Data | Null | 4 |
| | **Total** | **1196** |

![Distribuição dos subtipos MAC](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/final_version/results/plots/receiver_STA_20261206_213510_267249/frame_subtype_distribution.png)

A descodificação de tramas RTS e CTS permitiu confirmar que o recetor continua a identificar ambos os subtipos após a alteração da sincronização, embora este teste não permita determinar se pertencem aos mesmos pares consecutivos.

A melhoria quantitativa do PDR foi avaliada separadamente, utilizando sinais controlados.

- [Estudo de tramas consecutivas](Consecutive-Frame-Detection)
- [CSV da captura](https://github.com/Mariapeixoto12/SDR-project/blob/main/final_version/results/receiver_STA_20261206_213510_267249.csv)
- [Gráficos e resumo estatístico](https://github.com/Mariapeixoto12/SDR-project/tree/main/final_version/results/plots/receiver_STA_20261206_213510_267249)

## 4. Receção em direto no Wireshark

Para validar a interpretação das tramas MAC através de uma ferramenta externa, estabelecemos temporariamente uma ligação UDP entre a saída do WiFi Decode MAC e o Wireshark.

Utilizámos o canal 6, uma taxa de amostragem configurada de 20 MS/s, ganho automático Slow Attack e o equalizador STA.

| Parâmetro | Resultado |
|---|---:|
| Tempo de execução (s) | 20,03 |
| Tramas válidas no GNU Radio | 910 |
| Tramas recebidas no Wireshark | 910 |
| Tramas de controlo | 820 |
| Tramas de dados (Null) | 81 |
| Tramas de gestão | 9 |
| SNR médio (dB) | 24,21 |

Verificámos que o Wireshark recebeu as 910 tramas validadas pelo recetor, coincidindo também a distribuição dos tipos de trama.

Numa repetição da demonstração, conseguimos descodificar 1032 tramas em aproximadamente 12 segundos.

![Captura de tramas no Wireshark](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/final_version/wireshark_demo_1032.jpg)

A concordância entre as contagens permitiu validar o encaminhamento das tramas descodificadas para o Wireshark.

- [Resultados da captura](https://github.com/Mariapeixoto12/SDR-project/blob/main/final_version/results/wireshark_ao_vivo.csv)
- [Configuração do Wireshark](Final-Receiver-Implementation#visualização-das-tramas-no-wireshark)

## 5. Ensaio de ganho do Pluto

Para avaliar a influência do ganho na receção, realizámos três testes de 20 segundos para cada configuração, mantendo o canal 6, o equalizador STA e a taxa de amostragem configurada de 20 MS/s.

Durante os testes, enviámos regularmente pings de 800 bytes para o mesmo router, estando também presente o restante tráfego Wi-Fi do canal.

| Ganho | Mediana de tramas válidas | Mínimo–máximo | Mediana do SNR médio (dB) | Taxa mediana recebida (MS/s) |
|---|---:|---:|---:|---:|
| Manual — 20 dB | 804 | 174–2424 | 19,00 | 4,93 |
| Manual — 40 dB | 2174 | 1532–2738 | 29,65 | 4,86 |
| Manual — 60 dB | 1450 | 631–4159 | 24,75 | 4,59 |
| Slow Attack | 2134 | 1606–2788 | 26,94 | 4,58 |

![Resultados do ensaio de ganho](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/final_version/ganho_pluto_resultados.png)

O ganho manual de 40 dB apresentou a maior mediana de tramas válidas e de SNR médio nas condições testadas.

No entanto, tendo em conta a variabilidade dos resultados e das condições de receção, optámos por manter o modo automático Slow Attack como configuração inicial do recetor.

[Resultados dos 12 testes](https://github.com/Mariapeixoto12/SDR-project/blob/main/final_version/results/ensaio_ganho_pluto.csv)

## 6. Limitações da avaliação experimental

Durante os testes com o ADALM-Pluto, continuámos a observar overflows, indicando que nem todas as amostras adquiridas foram processadas pelo recetor.

Como não controlámos o tráfego Wi-Fi transmitido, o número de tramas válidas não permite estabelecer diretamente uma comparação de PDR entre os diferentes testes.

Por esse motivo, realizámos a avaliação quantitativa do PDR e dos parâmetros de sincronização separadamente, utilizando gravações controladas.

- [Packet Delivery Ratio](Packet-Delivery-Ratio)
- [Consecutive Frame Detection](Consecutive-Frame-Detection)

## 7. Conclusão

Com a versão final do recetor, conseguimos:

- Receber e descodificar sinais IEEE 802.11 OFDM reais através do ADALM-Pluto.
- Identificar diferentes modulações, tipos e subtipos de tramas MAC.
- Melhorar a descodificação de tramas consecutivas através da alteração dos parâmetros de sincronização.
- Alterar o algoritmo de equalização durante a execução.
- Avaliar a influência do ganho na receção.
- Visualizar as tramas descodificadas no Wireshark.
- Automatizar a recolha e análise dos resultados experimentais.

Os testes realizados permitiram validar o funcionamento da cadeia de receção desenvolvida ao longo do projeto e avaliar experimentalmente os melhoramentos introduzidos.

## 8. Ficheiros experimentais

- [Resultados experimentais do recetor final](https://github.com/Mariapeixoto12/SDR-project/tree/main/final_version/results)
- [Implementação e configuração do recetor final](Final-Receiver-Implementation)