## 1. Objetivo

Após a integração do melhoramento relativo às tramas consecutivas, voltámos a testar o recetor final com o ADALM-Pluto, utilizando o equalizador STA e a configuração de sincronização de 240 amostras.

Pretendemos validar o funcionamento do recetor após esta alteração e analisar as características das tramas descodificadas.

## 2. Resultados gerais

| Parâmetro | Valor |
|---|---:|
| Equalizador | STA |
| Sync Length / Delay | 240 amostras |
| Tramas MAC válidas | 1196 |
| Tempo até à última trama registada | 37,812 s |
| SNR médio | 23,11 dB |
| SNR mínimo | 2,80 dB |
| SNR máximo | 39,88 dB |
| Desvio-padrão do SNR | 7,19 dB |
| CFO médio | -5,75 kHz |
| CFO absoluto médio | 8,61 kHz |

## 3. Análise do SNR

![Evolução do SNR](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/final_version/results/plots/receiver_STA_20261206_213510_267249/snr_evolution.png)

Verificámos que o SNR apresentou variações significativas ao longo da receção, com uma média de 23,11 dB.

Metade das tramas apresentou valores de SNR entre 19,60 e 28,58 dB. No entanto, conseguimos também descodificar tramas com valores inferiores.

Estas variações podem estar associadas às diferentes condições de propagação, à presença de interferências e à receção de sinais provenientes de diferentes transmissores.

O SNR apresentado corresponde a uma estimativa realizada para cada trama válida e não a uma medição contínua das condições do canal.

## 4. Análise do CFO

![Evolução do CFO](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/final_version/results/plots/receiver_STA_20261206_213510_267249/cfo_evolution.png)

Observámos uma predominância de valores negativos de CFO, correspondentes a aproximadamente 90,6% das tramas descodificadas.

O CFO médio foi de -5,75 kHz.

![CFO absoluto](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/final_version/results/plots/receiver_STA_20261206_213510_267249/absolute_cfo_evolution.png)

Através do CFO absoluto, conseguimos avaliar a magnitude do desvio de frequência independentemente do seu sinal.

Obtivemos um valor médio de 8,61 kHz, tendo sido observados desvios superiores a 20 kHz em algumas tramas.

Apesar destes desvios, conseguimos descodificar as tramas, confirmando o funcionamento da cadeia de sincronização em condições reais.

Importa referir que estes valores correspondem ao desvio de frequência estimado e não ao erro residual após a correção.

## 5. Número de tramas válidas

![Tramas válidas acumuladas](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/final_version/results/plots/receiver_STA_20261206_213510_267249/cumulative_frames.png)

Através deste gráfico, verificámos que a contabilização das tramas válidas não ocorreu de forma uniforme ao longo do tempo.

Nos últimos 2,812 segundos do registo, foram contabilizadas 618 tramas, correspondentes a aproximadamente 51,7% do total.

Este comportamento pode estar associado à variação do tráfego Wi-Fi presente no canal e às limitações na aquisição e no processamento das amostras.

Os instantes registados correspondem ao processamento das mensagens pelo MAC Frame Counter e não necessariamente aos instantes exatos de receção das tramas pelo ar.

Como não controlámos o número de tramas transmitidas, o declive deste gráfico representa a taxa de contabilização das tramas descodificadas e não o PDR.

## 6. Modulações e SNR

![Distribuição das modulações](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/final_version/results/plots/receiver_STA_20261206_213510_267249/modulation_distribution.png)

| Modulação | Tramas válidas | SNR médio (dB) |
|---|---:|---:|
| BPSK | 117 | 15,40 |
| QPSK | 192 | 21,17 |
| 16-QAM | 887 | 24,54 |
| 64-QAM | 0 | — |

Verificámos uma predominância de tramas 16-QAM, correspondentes a aproximadamente 74% das tramas descodificadas.

A ausência de tramas 64-QAM não significa que o recetor não seja capaz de descodificar esta modulação, uma vez que não controlámos as características das tramas transmitidas.

![SNR por modulação](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/final_version/results/plots/receiver_STA_20261206_213510_267249/snr_by_modulation.png)

As tramas BPSK apresentaram, em média, valores de SNR inferiores aos das tramas QPSK e 16-QAM.

Este comportamento é consistente com a maior robustez da modulação BPSK, cuja constelação apresenta uma maior separação entre símbolos para a mesma energia média.

No entanto, existe uma sobreposição das distribuições de SNR das diferentes modulações.

Como analisámos apenas as tramas corretamente descodificadas e não controlámos os coding rates nem as condições de transmissão, não podemos determinar através deste teste o SNR mínimo necessário para cada modulação.

A influência do SNR na descodificação das diferentes combinações de modulação e codificação foi avaliada separadamente no [estudo do PDR](Packet-Delivery-Ratio).

## 7. Análise das tramas MAC

![Distribuição dos tipos MAC](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/final_version/results/plots/receiver_STA_20261206_213510_267249/frame_type_distribution.png)

Das 1196 tramas descodificadas, 1192 eram tramas de controlo, correspondentes a aproximadamente 99,7% do total.

![Distribuição dos subtipos MAC](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/final_version/results/plots/receiver_STA_20261206_213510_267249/frame_subtype_distribution.png)

| Subtipo | Tramas válidas |
|---|---:|
| RTS | 436 |
| CTS | 362 |
| Block ACK | 333 |
| ACK | 58 |
| CF-End | 3 |
| Null | 4 |

A predominância de tramas RTS, CTS e Block ACK evidencia a presença de mecanismos de controlo de acesso ao meio e confirmação da receção no tráfego observado.

Conseguimos também confirmar que, após a alteração da sincronização, o recetor continuava a descodificar tramas RTS e CTS.

Contudo, não verificámos se estas tramas pertenciam aos mesmos pares consecutivos nem medimos a separação temporal entre elas.

Assim, este ensaio constitui uma validação do funcionamento do recetor com sinais reais, mas não uma avaliação quantitativa da descodificação de tramas consecutivas.

Essa avaliação foi realizada separadamente no [estudo de tramas consecutivas](Consecutive-Frame-Detection).

## 8. Conclusão

Com este teste, conseguimos validar o funcionamento do recetor final após a alteração dos parâmetros de sincronização para 240 amostras.

A análise dos resultados permitiu observar a variabilidade do SNR, do CFO e da atividade do canal, bem como confirmar a descodificação de diferentes modulações e a interpretação dos campos do cabeçalho MAC.

Como não conhecemos o número total de tramas transmitidas, não foi possível calcular o PDR nem determinar a influência quantitativa da alteração da sincronização na receção de sinais Wi-Fi reais.

## Ficheiros

- [CSV da captura](https://github.com/Mariapeixoto12/SDR-project/blob/main/final_version/results/receiver_STA_20261206_213510_267249.csv)
- [Gráficos gerados](https://github.com/Mariapeixoto12/SDR-project/tree/main/final_version/results/plots/receiver_STA_20261206_213510_267249)
- [Resumo estatístico](https://github.com/Mariapeixoto12/SDR-project/blob/main/final_version/results/plots/receiver_STA_20261206_213510_267249/summary.csv)