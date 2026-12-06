
# Dimensão e modulação das tramas - Resultados experimentais

## 1. Configuração experimental

| Parâmetro | Valor |
|---|---|
| Frequência de amostragem | 20 MHz |
| Taxa de reprodução (testes finais) | 100000 amostras/s |
| Payload da aplicação | 1500 bytes |
| Número de tramas geradas por gravação | 20 |
| Perturbações adicionais no canal | Nenhuma |
| Threshold / Min Plateau | 0.8 / 16 |
| Janela de autocorrelação | 48 amostras |

## 2. Validação das gravações

| Gravação | Amostras originais | Amostras nulas acrescentadas | Amostras após padding | Candidatos a preâmbulo |
|---|---:|---:|---:|---:|
| 64-QAM 3/4 | 118784 | 2000 | 120784 | 20 |
| BPSK 1/2 | 845312 | 5000 | 850312 | 20 |

Através da análise independente da autocorrelação, identificámos 20 candidatos a preâmbulo em cada uma das gravações originais.

Na gravação 64-QAM, verificámos uma separação de 5961 amostras entre deteções, com patamares de 127 amostras. Na gravação BPSK, a separação foi de 42281 amostras.

Os índices apresentados correspondem às posições das janelas utilizadas na análise e não necessariamente ao instante exato de início de cada trama.

![Validação dos preâmbulos](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/frame_size_modulation/qam_preamble_validation.png)

*Figura 1 - Identificação de 20 candidatos a preâmbulo na gravação original 64-QAM.*

## 3. Análise da sincronização - 64-QAM

| Método de soma | Equalizador | Padding | Tags de sincronização | Tramas válidas |
|---|---|---|---:|---:|
| Moving Average, max_iter 4096 | LS | Não | 29 | 14/20 |
| Moving Average, max_iter 48 | LS | Não | 20 | 19/20 |
| Moving Average, max_iter 48 | LS | Sim | 20 | 20/20 |
| Moving Average, max_iter 48 | LMS | Sim | 22 | 18/20 |
| FIR | LS | Sim | — | 20/20 |
| FIR | LMS | Sim | — | 20/20 |
| FIR | COMB | Sim | — | 20/20 |
| FIR | STA | Sim | — | 20/20 |

Durante os testes com os blocos Moving Average, observámos um número de tags de sincronização superior aos 20 candidatos a preâmbulo identificados anteriormente.

Após substituirmos os dois blocos Moving Average por filtros FIR, conseguimos descodificar as 20 tramas com todos os equalizadores testados.

O número de tags de sincronização dos quatro testes finais com FIR não foi registado separadamente nesta tabela.

## 4. Tramas BPSK de maior duração

Inicialmente, acrescentámos 2000 amostras nulas ao final da gravação BPSK. Utilizando o equalizador STA, conseguimos descodificar 19 das 20 tramas transmitidas.

Posteriormente, aumentámos o padding para 5000 amostras e utilizámos o equalizador LS, conseguindo descodificar todas as tramas.

![Resultados finais BPSK](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/frame_size_modulation/bpsk_final_statistics.png)

*Figura 2 - Descodificação das 20 tramas BPSK com o equalizador LS, durante uma execução de 8.53 segundos.*

Como alterámos simultaneamente o equalizador e o número de amostras de padding, não podemos atribuir esta melhoria exclusivamente ao aumento do padding.

## 5. Resultados finais

| Modulação | Equalizador | Tramas válidas |
|---|---|---:|
| 64-QAM 3/4 | LS | 20/20 |
| 64-QAM 3/4 | LMS | 20/20 |
| 64-QAM 3/4 | COMB | 20/20 |
| 64-QAM 3/4 | STA | 20/20 |
| BPSK 1/2 | LS | 20/20 |

Em todos os testes finais apresentados, conseguimos descodificar as 20 tramas transmitidas.

Estes resultados correspondem a gravações controladas, sem perturbações adicionais no canal, e não à receção de tráfego Wi-Fi real.

Os valores elevados de SNR obtidos não são representativos de um canal físico real.

Para além disso, como utilizámos o bloco Throttle para controlar a taxa de reprodução das amostras, estes resultados não permitem avaliar o desempenho computacional do recetor em tempo real.

## 6. Dados experimentais

- [Todos os ficheiros CSV](https://github.com/Mariapeixoto12/SDR-project/tree/main/enhancements/frame_generation_sync/results)
- [Moving Average - LS, max_iter 4096](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/results/receiver_LS_20261205_182814_036939.csv)
- [Moving Average - LS, max_iter 48](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/results/receiver_LS_20261205_183033_118773.csv)
- [Moving Average - LS, com padding](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/results/receiver_LS_20261205_183322_300324.csv)
- [Moving Average - LMS, com padding](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/results/receiver_LMS_20261205_183525_255089.csv)
- [Resultados finais BPSK - LS](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/results/receiver_LS_20261205_215240_205463.csv)
- [Imagens dos resultados experimentais](https://github.com/Mariapeixoto12/SDR-project/tree/main/prints/frame_size_modulation)

## 7. Conclusão

A implementação do gerador controlado de tramas permitiu validar o recetor utilizando um número conhecido de tramas transmitidas e diferentes modulações, correspondentes a durações de trama significativamente diferentes.

A substituição dos blocos Moving Average por filtros FIR permitiu descodificar todas as tramas nos testes finais realizados com 64-QAM e no teste BPSK com o equalizador LS.

Estes resultados justificaram a utilização dos filtros FIR na cadeia de sincronização do recetor final, embora não permitam concluir que esta implementação apresenta melhor desempenho em todas as condições de canal.

As gravações geradas foram posteriormente utilizadas nas experiências de multipath, fading e adaptação do comprimento de processamento das tramas.

## 8. Tramas consecutivas

Usámos a gravação controlada de 20 tramas em 64-QAM 2/3, com 100 bytes de payload. A gravação tinha 1000 amostras a zero entre tramas. Alterámos apenas o número de zeros entre o fim de uma trama e o início da próxima. O início e o fim da gravação mantiveram amostras a zero.

Reproduzimos cada sequência no recetor final, com STA e sem acrescentar ruído. Contámos os números de sequência distintos à saída do WiFi Decode MAC, que já verificou o CRC.

| Intervalo em amostras | Intervalo a 20 MS/s | Tramas válidas |
|---:|---:|---:|
| 2000 | 100,00 µs | 20/20 |
| 1000 | 50,00 µs | 20/20 |
| 500 | 25,00 µs | 20/20 |
| 320 | 16,00 µs | 20/20 |
| 300 | 15,00 µs | 20/20 |
| 280 | 14,00 µs | 20/20 |
| 240 | 12,00 µs | 1/20 |
| 200 | 10,00 µs | 1/20 |
| 160 | 8,00 µs | 1/20 |
| 80 | 4,00 µs | 1/20 |
| 40 | 2,00 µs | 1/20 |
| 20 | 1,00 µs | 1/20 |
| 10 | 0,50 µs | 1/20 |
| 5 | 0,25 µs | 1/20 |
| 0 | 0,00 µs | 1/20 |

O menor intervalo testado com 20/20 tramas foi **280 amostras**. O resultado aplica-se à gravação de 64-QAM testada em condições ideais. [Gravação de partida](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/signals/64qam_100bytes_20.bin) · [CSV dos ensaios](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/results/tramas_consecutivas_64qam.csv)

![Tabela dos 15 intervalos testados exportada do CSV](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/frame_size_modulation/tramas_consecutivas_resultados.png)
