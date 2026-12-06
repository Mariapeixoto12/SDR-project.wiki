
## Geração dos sinais

Partimos do circuito de geração controlada de tramas desenvolvido anteriormente e alterámos o número de amostras introduzidas antes e depois de cada trama no bloco Packet Pad, de forma a obter diferentes intervalos entre tramas.

| Parâmetro | Valor |
|---|---|
| Número de tramas | 20 |
| Payload | 100 bytes |
| Modulação | 64-QAM |
| Coding Rate | 2/3 |
| Sampling Rate | 20 MS/s |
| Equalizador | LS |
| AWGN | Desativado |

Guardámos os sinais em ficheiros binários, permitindo utilizar as mesmas gravações nos diferentes testes.

## Análise dos intervalos entre tramas

Desenvolvemos um script em Python para identificar os preâmbulos através da autocorrelação normalizada e estimar os intervalos entre tramas consecutivas.

Sabendo que cada trama é constituída por 880 amostras, calculámos o intervalo entre tramas através da diferença entre as posições de dois preâmbulos consecutivos, descontando o comprimento da trama.

| Intervalo nominal | Intervalo estimado |
|---:|---:|
| 50 µs | 50,05 µs |
| 25 µs | 37,55 µs |
| 16 µs | 16,05 µs |
| 10 µs | 10,05 µs |
| 5 µs | 5,05 µs |

Acrescentámos ainda 5000 amostras nulas no final das gravações para permitir a conclusão do processamento da última trama.

## Alteração da sincronização

Apesar de identificarmos os 20 preâmbulos nas gravações, verificámos que o recetor não conseguia descodificar todas as tramas quando o intervalo entre estas era reduzido.

Uma possível explicação está relacionada com o atraso associado ao WiFi Sync Long, uma vez que a deteção de uma nova trama pode interromper o encaminhamento das últimas amostras da trama anterior.

Assim, reduzimos o Sync Length e o Delay associado ao WiFi Sync Long de 320 para 240 amostras.

| Parâmetro | Original | Alterado |
|---|---:|---:|
| Sync Length | 320 | 240 |
| Delay | 320 | 240 |
| Threshold | 0,8 | 0,8 |
| Min Plateau | 16 | 16 |
| NWin | 48 | 48 |

A alteração corresponde a uma redução do atraso associado de 16 µs para 12 µs, considerando uma taxa de amostragem de 20 MS/s.

Testámos também valores inferiores, de 200 e 160 amostras.

## Ficheiros utilizados

- [Gerador de tramas](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/consecutive_frames/consecutive_frames_generator.grc)
- [Recetor](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/consecutive_frames/consecutive_frames_receiver.grc)
- [Script de análise dos intervalos](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/consecutive_frames/check_gaps.py)