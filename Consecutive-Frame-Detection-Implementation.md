## 1. Motivação

Uma das limitações identificadas no artigo de Bloessl et al. está relacionada com a receção de tramas consecutivas, particularmente quando o intervalo entre estas é reduzido.

Na implementação descrita no artigo, a deteção de novos preâmbulos durante o processamento de uma trama constituía uma limitação do recetor.

Contudo, a versão atual do WiFi Sync Short já permite procurar novos preâmbulos durante o encaminhamento das amostras.

Pretendemos, assim, investigar se continuavam a existir limitações na descodificação de tramas consecutivas e avaliar a influência dos parâmetros de sincronização.

## 2. Geração dos sinais

Partimos do circuito de geração controlada de tramas desenvolvido anteriormente e alterámos o número de amostras introduzidas antes e depois de cada trama no bloco Packet Pad, de forma a obter diferentes intervalos entre tramas.

| Parâmetro | Valor |
|---|---|
| Número de tramas | 20 |
| Payload da aplicação | 100 bytes |
| Modulação | 64-QAM |
| Coding Rate | 2/3 |
| Sampling Rate | 20 MS/s |
| Equalizador | LS |
| AWGN | Desativado |

Guardámos os sinais em ficheiros binários, permitindo utilizar as mesmas gravações nos diferentes testes.

## 3. Comprimento das tramas

Considerando os 100 bytes do payload, os 24 bytes do cabeçalho MAC e os 4 bytes do FCS, obtivemos uma PSDU de 128 bytes.

Para a modulação 64-QAM 2/3, cada símbolo OFDM transporta 192 bits de dados.

O número de símbolos OFDM de dados é dado por:

$$
N_{SYM}=\left\lceil\frac{16+8\times128+6}{192}\right\rceil=6
$$

Consequentemente, o comprimento do PPDU é dado por:

$$
N_{SAMPLES}=400+80\times6=880
$$

A uma taxa de amostragem de 20 MS/s, cada trama apresenta uma duração de 44 µs, sem considerar as amostras adicionais entre tramas.

## 4. Análise dos intervalos entre tramas

Desenvolvemos um script em Python para identificar candidatos a preâmbulo através da autocorrelação normalizada e estimar os intervalos entre tramas consecutivas.

Sabendo que cada PPDU é constituído por 880 amostras, calculámos o intervalo entre tramas através da diferença entre as posições de duas deteções consecutivas, descontando o comprimento do PPDU.

$$
T_{gap}=\frac{n_{i+1}-n_i-880}{f_s}
$$

Em que:

- $n_i$ corresponde à posição da deteção atual.
- $n_{i+1}$ corresponde à posição da deteção seguinte.
- $f_s$ corresponde à frequência de amostragem.

Obtivemos os seguintes intervalos:

| Intervalo nominal | Intervalo estimado |
|---:|---:|
| 50 µs | 50,05 µs |
| 25 µs | 37,55 µs |
| 16 µs | 16,05 µs |
| 10 µs | 10,05 µs |
| 5 µs | 5,05 µs |

Utilizámos os intervalos estimados na análise experimental, uma vez que estes correspondem às separações observadas nas gravações.

Os índices identificados pelo script correspondem às posições das janelas de autocorrelação e não necessariamente ao instante exato de início de cada trama.

Acrescentámos ainda 5000 amostras nulas no final das gravações, de forma a permitir a conclusão do processamento da última trama.

## 5. Alteração da sincronização

Apesar de identificarmos 20 candidatos a preâmbulo em cada gravação, verificámos que o recetor não conseguia descodificar todas as tramas quando o intervalo entre estas era reduzido.

Analisámos, assim, a implementação dos blocos WiFi Sync Short e WiFi Sync Long.

O WiFi Sync Long recebe duas versões do sinal proveniente do WiFi Sync Short: uma diretamente e outra atrasada pelo número de amostras definido no parâmetro Sync Length.

Quando é recebida uma nova etiqueta de sincronização, o bloco pode interromper o processamento da trama anterior e iniciar a sincronização da trama seguinte.

Uma possível explicação para os resultados observados está relacionada com a interrupção do processamento da trama anterior enquanto ainda existem amostras por encaminhar no ramo atrasado.

Decidimos, assim, reduzir simultaneamente o Sync Length e o Delay associado ao WiFi Sync Long.

| Parâmetro | Original | Alterado |
|---|---:|---:|
| Sync Length | 320 | 240 |
| Input Delay do Sync Long | 320 | 240 |
| Threshold | 0,8 | 0,8 |
| Min Plateau | 16 | 16 |
| NWin | 48 | 48 |

A alteração corresponde a uma redução do atraso associado de 16 µs para 12 µs, considerando uma taxa de amostragem de 20 MS/s.

A redução do Sync Length também reduz a janela utilizada na procura dos símbolos do preâmbulo longo, pelo que a diminuição deste parâmetro pode comprometer a sincronização.

Por este motivo, testámos também valores inferiores, de 200 e 160 amostras, para avaliar as limitações desta abordagem.

## 6. Integração no recetor final

Com base nos resultados experimentais, selecionámos a configuração de 240 amostras para o Sync Length e para o respetivo Delay.

Esta alteração foi integrada no recetor final, mantendo a implementação original dos blocos WiFi Sync Short e WiFi Sync Long.

Ao contrário do estudo de processamento adaptativo do comprimento das tramas, este melhoramento não implicou a substituição dos blocos de sincronização originais por uma implementação alternativa.

## 7. Ficheiros utilizados

- [Gerador de tramas](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/consecutive_frames/consecutive_frames_generator.grc)
- [Recetor](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/consecutive_frames/consecutive_frames_receiver.grc)
- [Script de análise dos intervalos](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/consecutive_frames/check_gaps.py)
- [Gravações e ficheiros associados](https://github.com/Mariapeixoto12/SDR-project/tree/main/enhancements/consecutive_frames)

Para analisar os intervalos entre tramas, executar a partir da pasta principal do projeto:

`python enhancements/consecutive_frames/check_gaps.py`

## Referências

- [An IEEE 802.11a/g/p OFDM Receiver for GNU Radio - Bloessl et al.](https://doi.org/10.1145/2491246.2491248)
- [Implementação do WiFi Sync Short](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/sync_short.cc)
- [Implementação do WiFi Sync Long](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.10/lib/sync_long.cc)

---

- [Resultados experimentais](Consecutive-Frame-Detection-Results)
- [Geração controlada de tramas](Controlled-Frame-Generation-and-Synchronization-Reliability)
- [Processamento adaptativo do comprimento das tramas](Adaptive-Frame-Length-Processing)