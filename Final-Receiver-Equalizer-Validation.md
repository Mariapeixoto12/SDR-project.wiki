## 1. Objetivo

Pretendemos validar o funcionamento do mecanismo de seleção do equalizador durante a execução do recetor, utilizando sinais Wi-Fi reais.

## 2. Procedimento experimental

Iniciámos a receção com o equalizador STA, utilizando o ADALM-Pluto no canal 6 (2,437 GHz).

Durante a execução, alterámos o equalizador para LMS através da interface gráfica, sem reiniciar o circuito.

Verificámos que as estatísticas foram reiniciadas e que foi criado automaticamente um novo ficheiro CSV.

## 3. Resultados

Após a alteração para LMS, obtivemos os seguintes resultados:

| Parâmetro | Valor |
|---|---:|
| Equalizador | LMS |
| Tramas MAC válidas | 8 |
| Tempo até à última trama | 7,234 s |
| SNR médio | 23,61 dB |
| CFO médio | 6,01 kHz |
| CFO absoluto médio | 8,15 kHz |

![Tramas válidas acumuladas](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/final_version/results/plots/receiver_LMS_20261206_155547_120018/cumulative_frames.png)

O gráfico permite verificar que o recetor continuou a descodificar tramas após a alteração do equalizador.

Foram descodificadas duas tramas BPSK e seis tramas 16-QAM, correspondentes a quatro RTS, três ACK e uma QoS Null.

## 4. Conclusão

Conseguimos validar a alteração dinâmica do equalizador sem interromper a execução do recetor, guardando separadamente os resultados de cada segmento de receção.

Este teste teve como objetivo validar a funcionalidade implementada e não comparar o desempenho dos equalizadores, uma vez que não controlámos o tráfego transmitido.

## Ficheiros

- [Resultados e gráficos](https://github.com/Mariapeixoto12/SDR-project/tree/main/final_version/results/plots/receiver_LMS_20261206_155547_120018)
- [Runtime Equalizer Selection](Runtime-Equalizer-Selection)
- [Channel Equalization Performance](Channel-Equalization-Performance)