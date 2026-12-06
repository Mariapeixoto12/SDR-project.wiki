## 1. Objetivo

O objetivo deste estudo consistiu em avaliar o Packet Delivery Ratio (PDR) do recetor IEEE 802.11 OFDM em função do SNR, considerando diferentes modulações e algoritmos de equalização.

O PDR corresponde à percentagem de tramas transmitidas que o recetor consegue recuperar corretamente:

$$
PDR=\frac{N_{valid}}{N_{transmitted}}\times100
$$

Por exemplo, se transmitirmos 20 tramas e 7 passarem na verificação de CRC do WiFi Decode MAC, obtemos um PDR de 35%.

## 2. Implementação

Partimos do circuito desenvolvido anteriormente para avaliar o desempenho dos equalizadores na presença de ruído AWGN.

O circuito original utiliza a gravação da Week 5 e o bloco Channel Model para introduzir ruído. Na configuração guardada, utiliza o equalizador STA, um Noise Voltage de 0,60 e os blocos de visualização do GNU Radio.

Na versão desenvolvida para a análise do PDR:

- Substituímos a gravação original por sinais com um número conhecido de tramas.
- Mantivemos a cadeia principal de receção.
- Passámos a configurar o ruído em função do SNR pretendido, em dB.
- Acrescentámos o cálculo automático do PDR ao MAC Frame Counter.

A contagem é realizada à saída do WiFi Decode MAC, após a verificação do CRC.

### Ficheiros associados

- [Circuito de partida](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/equalizer_performance/noise/equalizer_noise_comparison.grc)
- [Circuito de análise do PDR](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/pdr_analysis.grc)
- [Código Python](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/pdr_analysis.py)
- [Programa de geração dos gráficos](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/gerar_graficos.py)

O GNU Radio Companion gera o ficheiro `pdr_analysis.py` a partir do circuito quando utilizamos F5 ou F6.

Durante a execução, o contador apresenta o PDR na consola e guarda os resultados individuais das tramas válidas num ficheiro CSV.

## 3. Validação inicial

Inicialmente, utilizámos uma gravação de referência com dez tramas 64-QAM, guardada no ficheiro `64qam_referencia.bin`.

Com `awgn_on = False`, o Channel Model não acrescenta ruído e o File Source lê a gravação uma única vez.

Obtivemos os seguintes resultados:

| Parâmetro | Resultado |
|---|---:|
| Tramas transmitidas | 10 |
| Tramas válidas | 10 |
| PDR | 100% |

![Controlo sem ruído](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/enhancements/pdr_analysis/results/controlo_consola.png)

*Figura 1 - Validação inicial do cálculo do PDR, com dez tramas válidas.*

O ficheiro CSV obtido contém dez linhas de dados, correspondentes às dez tramas que passaram na verificação do CRC.

- [Gravação de referência](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/64qam_referencia.bin)
- [CSV das dez tramas](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/results/controlo_10_tramas.csv)

## 4. Comparação de modulações

### Configuração experimental

Utilizámos o Controlled Frame Generator para gerar gravações com 20 tramas e um payload de 100 bytes.

O número de tramas geradas foi confirmado através das etiquetas `packet_len` à saída do transmissor OFDM.

As tramas recebidas foram comparadas com as transmitidas, contabilizando cada trama apenas uma vez.

Nos ensaios sem ruído adicional, conseguimos descodificar as 20 tramas em todas as modulações. Realizámos também um controlo adicional com 64-QAM e um payload de 1500 bytes, obtendo igualmente 20/20 tramas válidas.

- [Circuito do gerador](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/wifi_loopback.grc)
- [Gravações e potências dos sinais](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/results/sinais_20_tramas.csv)

### Configuração do SNR

Medimos a potência do sinal nas regiões correspondentes às tramas, excluindo os intervalos sem transmissão.

A partir dessa potência, calculámos a potência de ruído necessária para obter o SNR pretendido:

$$
P_{noise}=\frac{P_{signal}}{10^{SNR_{dB}/10}}
$$

Confirmámos o SNR obtido através da comparação entre o sinal original e o sinal após a introdução do ruído.

É importante distinguir:

- **SNR alvo:** valor configurado no modelo de canal e utilizado nos gráficos de PDR.
- **Mean SNR:** estimativa apresentada pelo recetor, calculada a partir das tramas descodificadas com sucesso.

Utilizámos o equalizador LS durante toda a comparação de modulações.

### Resultados experimentais

![PDR em função do SNR](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/enhancements/pdr_analysis/results/pdr_20_tramas.png)

*Figura 2 - PDR em função do SNR para as quatro combinações de modulação e codificação.*

Os primeiros valores de SNR testados para os quais obtivemos 20/20 tramas válidas foram:

| Modulação e codificação | SNR alvo | PDR |
|---|---:|---:|
| BPSK 1/2 | 7 dB | 100% |
| QPSK 1/2 | 10 dB | 100% |
| 16-QAM 1/2 | 16 dB | 100% |
| 64-QAM 2/3 | 22 dB | 100% |

Observámos que as combinações de modulação e codificação de ordem superior necessitaram de valores de SNR mais elevados para atingir 100% de PDR nas condições testadas.

Este comportamento é consistente com a menor distância relativa entre os pontos das constelações de ordem superior, considerando a mesma potência média do sinal.

Contudo, os valores obtidos não representam requisitos mínimos universais de SNR, uma vez que dependem também da taxa de codificação, do comprimento das tramas, do equalizador e das condições do canal.

[Consultar os dados das medições](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/results/pdr_20_tramas.csv)

## 5. Comparação de equalizadores

### Configuração experimental

Para comparar os algoritmos de equalização, utilizámos a mesma gravação de 20 tramas 64-QAM 2/3, com os equalizadores LS, LMS, COMB e STA.

Mantivemos o parâmetro Seed do Channel Model em 42, permitindo reproduzir a mesma sequência de ruído para cada equalizador, para um determinado SNR.

Desta forma, procurámos garantir condições comparáveis entre os quatro algoritmos.

### Resultados experimentais

| SNR alvo | LS | LMS | COMB | STA |
|---|---:|---:|---:|---:|
| 18 dB | 0/20 | 0/20 | 12/20 | 11/20 |
| 19 dB | 7/20 | 5/20 | 18/20 | 17/20 |
| 20 dB | 17/20 | 12/20 | 20/20 | 18/20 |
| 22 dB | 20/20 | 18/20 | 20/20 | 20/20 |

![Comparação do PDR dos equalizadores](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/enhancements/pdr_analysis/results/pdr_equalizadores.png)

*Figura 3 - Comparação do PDR em função do SNR para os quatro equalizadores, utilizando 64-QAM 2/3.*

A 18 dB, os equalizadores LS e LMS não conseguiram descodificar nenhuma trama válida, enquanto o COMB e o STA obtiveram um PDR de 60% e 55%, respetivamente.

A 19 dB, obtivemos:

| Equalizador | PDR |
|---|---:|
| LS | 35% |
| LMS | 25% |
| COMB | 90% |
| STA | 85% |

O COMB foi o primeiro equalizador a atingir 100% de PDR nos valores de SNR testados, a 20 dB.

A 22 dB, os equalizadores LS, COMB e STA conseguiram descodificar todas as tramas, enquanto o LMS obteve um PDR de 90%.

As capturas da consola permitem confirmar os resultados obtidos a 19 dB:

- [LS - 7/20 tramas válidas](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/results/ls_19db_consola.png)
- [COMB - 18/20 tramas válidas](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/results/comb_19db_consola.png)

[Consultar os dados das medições](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/results/pdr_equalizadores.csv)

### Análise dos resultados

Nas condições de ruído AWGN testadas, os equalizadores COMB e STA apresentaram os melhores resultados para os valores de SNR mais baixos considerados.

Estes resultados complementam os ensaios de multipath e fading apresentados em [Channel Equalization Performance](Channel-Equalization-Performance), nos quais observámos que o comportamento dos equalizadores depende das características do canal.

Apesar dos resultados favoráveis do COMB neste ensaio, este equalizador apresentou limitações nos testes anteriores com multipath.

Assim, não podemos concluir que existe um equalizador universalmente superior.

## 6. Reprodução das experiências

### Repetir o ensaio a 19 dB

1. No File Source, selecionar a [gravação 64qam_100bytes_20.bin](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/signals/64qam_100bytes_20.bin).

2. Configurar os seguintes parâmetros:

| Parâmetro | Valor |
|---|---|
| tramas_enviadas | 20 |
| signal_power | 0.986888735 |
| awgn_on | True |
| snr_db | 19 |
| Seed | 42 |

3. Selecionar LS no WiFi Frame Equalizer e executar o circuito através de F6.

O resultado obtido foi:

`PDR: 7/20 = 35.0%`

4. Para repetir o ensaio com COMB, selecionar `ieee802_11.COMB` no WiFi Frame Equalizer e configurar `"COMB"` no campo Equalizer do contador, para identificar corretamente os resultados no CSV.

O resultado obtido foi:

`PDR: 18/20 = 90.0%`

Para testar outra modulação, selecionar a gravação correspondente na pasta `signals` e atualizar o valor de `signal_power`.

- [Gravações utilizadas](https://github.com/Mariapeixoto12/SDR-project/tree/main/enhancements/pdr_analysis/signals)
- [Potências dos sinais](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/results/sinais_20_tramas.csv)

### Geração dos gráficos

O programa `gerar_graficos.py` lê os dois ficheiros CSV de medições e gera automaticamente os gráficos apresentados nesta página.

A partir da pasta `enhancements/pdr_analysis/`, executar:

`python gerar_graficos.py`

- [Programa de geração dos gráficos](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/gerar_graficos.py)
- [Resultados experimentais](https://github.com/Mariapeixoto12/SDR-project/tree/main/enhancements/pdr_analysis/results)

## 7. Integração no recetor final

O recetor final mantém a cadeia de sincronização, FFT de 64 pontos, equalização e descodificação MAC com verificação do CRC.

A entrada por ficheiro foi substituída pelo ADALM-Pluto e foi integrada a possibilidade de selecionar o algoritmo de equalização durante a execução.

Os resultados deste estudo, juntamente com os testes de multipath e fading, justificam a disponibilização dos quatro equalizadores no recetor final, permitindo selecionar o algoritmo de acordo com as condições de receção.

- [Seleção dinâmica do equalizador](Runtime-Equalizer-Selection)
- [Circuito final](https://github.com/Mariapeixoto12/SDR-project/blob/main/final_version/week8_final_pluto.grc)

## 8. Conclusão

A utilização de gravações controladas permitiu avaliar quantitativamente o desempenho do recetor em função do SNR.

Os resultados demonstraram que:

- As combinações de modulação e codificação de ordem superior necessitaram de valores de SNR mais elevados para atingir 100% de PDR nas condições testadas.
- Os equalizadores COMB e STA apresentaram os melhores resultados nos ensaios com 64-QAM 2/3 e valores de SNR entre 18 e 20 dB.
- O desempenho dos equalizadores depende das condições do canal, não sendo possível identificar um algoritmo universalmente superior.

Cada ponto experimental corresponde a uma gravação de 20 tramas e a uma única realização de ruído. Consequentemente, os resultados não permitem generalizar os valores de PDR para outras realizações de ruído ou condições de comunicação.

Nos ensaios com sinais Wi-Fi reais, não controlámos o número total de tramas transmitidas, pelo que não foi possível calcular o PDR.

Nessas condições, a avaliação do recetor baseou-se no número de tramas válidas e nas estatísticas disponibilizadas durante a receção.

## Documentação complementar

- [Geração controlada de tramas](Controlled-Frame-Generation-and-Synchronization-Reliability)
- [Avaliação do desempenho dos equalizadores](Channel-Equalization-Performance)
- [Seleção dinâmica do equalizador](Runtime-Equalizer-Selection)
- [Resultados experimentais do recetor final](Final-Receiver-Results)