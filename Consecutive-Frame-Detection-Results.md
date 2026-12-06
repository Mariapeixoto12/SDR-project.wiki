
## Influência do intervalo entre tramas

Avaliámos o PDR para os diferentes intervalos entre tramas, utilizando a configuração original de 320 amostras e a configuração alterada de 240 amostras.

| Intervalo estimado | Tramas válidas (320) | Tramas válidas (240) | PDR (320) | PDR (240) |
|---:|---:|---:|---:|---:|
| 50,05 µs | 20/20 | 20/20 | 100% | 100% |
| 37,55 µs | 20/20 | 20/20 | 100% | 100% |
| 16,05 µs | 20/20 | 20/20 | 100% | 100% |
| 10,05 µs | 1/20 | 20/20 | 5% | 100% |
| 5,05 µs | 1/20 | 1/20 | 5% | 5% |

![PDR vs Interframe Gap](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/enhancements/consecutive_frames/results/pdr_vs_interframe_gap.png)

Com a alteração realizada, conseguimos aumentar o PDR de 5% para 100% para um intervalo de 10,05 µs, mantendo os resultados obtidos para os intervalos superiores.

## Avaliação de comprimentos de sincronização inferiores

Para perceber se seria possível melhorar a receção de tramas separadas por 5,05 µs, testámos valores inferiores de Sync Length e Delay.

| Sync Length / Delay | PDR |
|---:|---:|
| 320 | 5% |
| 240 | 5% |
| 200 | 5% |
| 160 | 0% |

![Synchronization Length Comparison](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/enhancements/consecutive_frames/results/sync_length_comparison.png)

Verificámos que continuar a reduzir estes parâmetros não melhorava os resultados, pelo que mantivemos a configuração de 240 amostras.

## Validação com BPSK

Para confirmar que a alteração não comprometia a descodificação de tramas de maior comprimento, utilizámos uma gravação de 20 tramas BPSK com um payload de 1500 bytes.

Obtivemos um PDR de 100%, conseguindo descodificar todas as tramas com a configuração de 240 amostras.

## Validação com o ADALM-Pluto

Após integrarmos a alteração no recetor final, realizámos um teste de receção de tráfego Wi-Fi real.

| Parâmetro | Resultado |
|---|---:|
| Equalizador | STA |
| Tempo de execução | 18,78 s |
| Tramas MAC válidas | 385 |
| Tramas por segundo | 20,50 |
| SNR médio | 24,34 dB |
| Tramas RTS | 153 |
| Tramas CTS | 98 |

Conseguimos confirmar que o recetor continuava a funcionar com sinais reais, incluindo a descodificação de tramas RTS e CTS.

Neste teste não foi possível calcular o PDR, uma vez que não conhecemos o número total de tramas transmitidas.

## Conclusão

A redução do Sync Length e do Delay permitiu melhorar a descodificação de tramas consecutivas para um intervalo de 10,05 µs, sem comprometer o desempenho nas restantes condições em que o recetor já funcionava corretamente.

Apesar de não termos conseguido resolver a limitação para intervalos de 5,05 µs, considerámos a configuração de 240 amostras mais adequada face aos resultados obtidos, pelo que a integrámos no recetor final.