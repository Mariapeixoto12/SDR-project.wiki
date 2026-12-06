## 1. Ensaio preliminar

Inicialmente, avaliámos a influência da separação temporal entre tramas consecutivas utilizando uma gravação controlada de 20 tramas em 64-QAM 2/3, com um payload de 100 bytes.

A gravação original apresentava 1000 amostras nulas entre tramas. Alterámos o número de amostras nulas entre o fim de uma trama e o início da seguinte, mantendo também amostras nulas no início e no final da gravação.

Utilizámos o equalizador STA, com um Sync Length e um Delay de 320 amostras, sem introduzir ruído adicional. Contabilizámos os números de sequência distintos à saída do WiFi Decode MAC, após a verificação do CRC.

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

![Resultados do ensaio preliminar](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/frame_size_modulation/tramas_consecutivas_resultados.png)

*Figura 1 - Resultados obtidos para os 15 intervalos entre tramas testados.*

O menor intervalo testado para o qual conseguimos descodificar todas as tramas foi de 280 amostras, correspondente a 14 µs.

Para intervalos iguais ou inferiores a 12 µs, apenas uma das 20 tramas foi descodificada.

Este ensaio permitiu identificar uma limitação do recetor na descodificação de tramas consecutivas, motivando uma análise mais detalhada dos parâmetros de sincronização.

- [Gravação de partida](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/signals/64qam_100bytes_20.bin)
- [CSV do ensaio preliminar](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/results/tramas_consecutivas_64qam.csv)

## 2. Influência do comprimento de sincronização

Posteriormente, gerámos novas gravações com diferentes intervalos entre tramas, utilizando o equalizador LS e mantendo desativada a introdução de ruído adicional.

Através da análise independente da autocorrelação, identificámos 20 candidatos a preâmbulo em cada gravação.

Avaliámos o PDR para os diferentes intervalos entre tramas, utilizando a configuração original de 320 amostras e a configuração alterada de 240 amostras.

| Intervalo estimado | Tramas válidas (320) | Tramas válidas (240) | PDR (320) | PDR (240) |
|---:|---:|---:|---:|---:|
| 50,05 µs | 20/20 | 20/20 | 100% | 100% |
| 37,55 µs | 20/20 | 20/20 | 100% | 100% |
| 16,05 µs | 20/20 | 20/20 | 100% | 100% |
| 10,05 µs | 1/20 | 20/20 | 5% | 100% |
| 5,05 µs | 1/20 | 1/20 | 5% | 5% |

![PDR vs Interframe Gap](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/enhancements/consecutive_frames/results/pdr_vs_interframe_gap.png)

*Figura 2 - PDR em função do intervalo entre tramas para as duas configurações de sincronização.*

Com a alteração realizada, conseguimos aumentar o PDR de 5% para 100% para um intervalo de 10,05 µs, correspondendo a uma melhoria de 95 pontos percentuais.

Mantivemos também a descodificação das 20 tramas para todos os intervalos superiores testados.

Estes resultados são consistentes com a hipótese de que o atraso associado ao WiFi Sync Long pode contribuir para as dificuldades observadas na descodificação de tramas consecutivas.

Contudo, não permitem identificar inequivocamente o mecanismo responsável pela perda de cada trama.

## 3. Avaliação de comprimentos de sincronização inferiores

Para perceber se seria possível melhorar a receção de tramas separadas por 5,05 µs, testámos valores inferiores de Sync Length e Delay.

| Sync Length / Delay | Tramas válidas | PDR |
|---:|---:|---:|
| 320 | 1/20 | 5% |
| 240 | 1/20 | 5% |
| 200 | 1/20 | 5% |
| 160 | 0/20 | 0% |

![Synchronization Length Comparison](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/enhancements/consecutive_frames/results/sync_length_comparison.png)

*Figura 3 - Influência do Sync Length e do Delay na descodificação de tramas separadas por 5,05 µs.*

Verificámos que continuar a reduzir estes parâmetros não melhorava os resultados.

Para a configuração de 160 amostras, não foi possível descodificar nenhuma trama válida.

Assim, considerámos que a configuração de 240 amostras apresentava o melhor compromisso entre os valores testados, permitindo melhorar a descodificação para um intervalo de 10,05 µs sem degradar os resultados obtidos para os intervalos superiores.

## 4. Validação com BPSK

Para verificar se a alteração comprometia a descodificação de tramas de maior duração, utilizámos uma gravação de 20 tramas BPSK 1/2, com um payload de 1500 bytes.

| Parâmetro | Valor |
|---|---|
| Modulação | BPSK 1/2 |
| Payload | 1500 bytes |
| Equalizador | LS |
| Sync Length | 240 |
| Delay | 240 |
| Tramas transmitidas | 20 |
| Tramas válidas | 20 |
| PDR | 100% |

Conseguimos descodificar todas as tramas, mantendo o resultado anteriormente obtido com a configuração de 320 amostras.

Este teste permitiu verificar que a alteração não comprometeu a descodificação da gravação BPSK considerada.

- [Gravação BPSK utilizada](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/bpsk_1500bytes_padded.bin)

## 5. Validação com o ADALM-Pluto

Após integrarmos a alteração no recetor final, realizámos um teste de receção de tráfego Wi-Fi real através do ADALM-Pluto.

| Parâmetro | Resultado |
|---|---:|
| Equalizador | STA |
| Sync Length | 240 amostras |
| Delay | 240 amostras |
| Tempo até à última trama registada | 37,812 s |
| Tramas MAC válidas | 1196 |
| SNR médio | 23,11 dB |
| Tramas RTS | 436 |
| Tramas CTS | 362 |

[CSV da execução](https://github.com/Mariapeixoto12/SDR-project/blob/main/final_version/results/receiver_STA_20261206_213510_267249.csv)

Conseguimos confirmar que o recetor continuava a funcionar com sinais Wi-Fi reais após a alteração dos parâmetros de sincronização.

Foram descodificadas tramas de diferentes tipos e subtipos MAC, incluindo RTS e CTS.

Contudo, como não controlámos a transmissão nem medimos a separação temporal entre estas tramas, a sua receção não permite confirmar que foram descodificados pares RTS/CTS consecutivos.

Neste teste também não foi possível calcular o PDR, uma vez que desconhecemos o número total de tramas transmitidas.

A análise completa desta execução encontra-se disponível em:

- [Receção de sinais Wi-Fi reais](Final-Receiver-WiFi-Reception)

## 6. Limitações experimentais

O ensaio preliminar e os testes de alteração do Sync Length foram realizados com gravações e equalizadores diferentes, pelo que devem ser interpretados como experiências distintas.

Os resultados obtidos para os intervalos de 10,05 µs e 5,05 µs correspondem às condições específicas das gravações controladas utilizadas, sem perturbações adicionais no canal.

Nos testes de alteração do Sync Length, o PDR foi calculado a partir do número de tramas contabilizadas à saída do WiFi Decode MAC. O contador não realiza uma verificação independente dos números de sequência para excluir eventuais duplicados.

A alteração não garante a descodificação de todas as tramas consecutivas em condições reais de comunicação, particularmente na presença de ruído, multipath ou fading.

## 7. Dados experimentais

Os circuitos, gravações, scripts, ficheiros CSV e gráficos encontram-se disponíveis em:

- [Ficheiros do melhoramento](https://github.com/Mariapeixoto12/SDR-project/tree/main/enhancements/consecutive_frames)
- [Resultados experimentais](https://github.com/Mariapeixoto12/SDR-project/tree/main/enhancements/consecutive_frames/results)
- [Ficheiros CSV individuais](https://github.com/Mariapeixoto12/SDR-project/tree/main/enhancements/consecutive_frames/results/raw)

## 8. Conclusão

A redução do Sync Length e do Delay de 320 para 240 amostras permitiu aumentar o PDR de 5% para 100% para tramas separadas por aproximadamente 10,05 µs.

Mantivemos os resultados obtidos para os intervalos superiores e confirmámos a descodificação das 20 tramas da gravação BPSK de maior duração.

Apesar de não termos conseguido resolver a limitação para intervalos de 5,05 µs, considerámos a configuração de 240 amostras mais adequada face aos resultados obtidos.

Por este motivo, integrámos esta alteração no recetor final, mantendo os blocos de sincronização originais.

A receção de sinais Wi-Fi reais através do ADALM-Pluto permitiu validar o funcionamento do recetor após a integração deste melhoramento.

---

- [Consultar a implementação](Consecutive-Frame-Detection-Implementation)
- [Implementação do recetor final](Final-Receiver-Implementation)
- [Resultados do recetor final](Final-Receiver-Results)