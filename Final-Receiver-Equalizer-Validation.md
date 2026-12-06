## 1. Objetivo

Pretendemos validar o funcionamento do mecanismo de seleção do equalizador durante a execução do recetor, utilizando sinais Wi-Fi reais.

## 2. Procedimento experimental

Iniciámos a receção com o equalizador STA, utilizando o ADALM-Pluto no canal 6 (2,437 GHz).

| Parâmetro | Valor |
|---|---|
| Frequência central | 2,437 GHz |
| Equalizador inicial | STA |
| Equalizador selecionado durante a execução | LMS |
| Sync Length / Delay | 320 amostras |

Durante a execução, alterámos o equalizador para LMS através da interface gráfica, sem reiniciar o circuito.

Verificámos que as estatísticas foram reiniciadas e que foi criado automaticamente um novo ficheiro CSV.

Este ensaio foi realizado antes da redução do Sync Length e do respetivo Delay para 240 amostras.

## 3. Resultados

Após a alteração para LMS, obtivemos os seguintes resultados:

| Parâmetro | Valor |
|---|---:|
| Equalizador | LMS |
| Tramas MAC válidas | 8 |
| Tempo até à última trama registada | 7,234 s |
| SNR médio | 23,61 dB |
| CFO médio | 6,01 kHz |
| CFO absoluto médio | 8,15 kHz |

![Tramas válidas acumuladas](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/final_version/results/plots/receiver_LMS_20261206_155547_120018/cumulative_frames.png)

O gráfico permite verificar que o recetor continuou a descodificar tramas após a alteração do equalizador.

Foram descodificadas duas tramas BPSK e seis tramas 16-QAM, correspondentes a quatro RTS, três ACK e uma QoS Null.

## 4. Conclusão

Conseguimos validar a alteração dinâmica do equalizador sem interromper a execução do recetor, guardando separadamente os resultados de cada segmento de receção.

Este teste teve como objetivo validar a funcionalidade implementada e não comparar o desempenho dos equalizadores, uma vez que não controlámos o tráfego transmitido.

Não foi avaliada a existência de perdas de tramas durante a transição entre equalizadores.

Além disso, as tramas que ainda se encontram em processamento no momento da alteração podem ser contabilizadas no segmento correspondente ao novo equalizador, conforme discutido no estudo de seleção dinâmica do equalizador.

O mecanismo de seleção dinâmica foi mantido na versão final do recetor, embora este ensaio específico não tenha sido repetido após a alteração da sincronização para 240 amostras.

## Ficheiros

- [CSV do segmento LMS](https://github.com/Mariapeixoto12/SDR-project/blob/main/final_version/results/receiver_LMS_20261206_155547_120018.csv)
- [Resultados e gráficos](https://github.com/Mariapeixoto12/SDR-project/tree/main/final_version/results/plots/receiver_LMS_20261206_155547_120018)
- [Runtime Equalizer Selection](Runtime-Equalizer-Selection)
- [Channel Equalization Performance](Channel-Equalization-Performance)