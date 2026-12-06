## 1. Configuração experimental

Para avaliar o funcionamento do mecanismo adaptativo, utilizámos as gravações controladas geradas anteriormente, constituídas por 20 tramas com um payload de aplicação de 1500 bytes, correspondente a uma PSDU de 1528 bytes.

Mantivemos os seguintes parâmetros durante os testes:

| Parâmetro | Valor |
|---|---|
| Equalizador | LS |
| Sample Rate | 20 MHz |
| Playback Rate | 100000 amostras/s |
| Threshold | 0.8 |
| Minimum Plateau | 16 |
| Perturbações adicionais no canal | Nenhuma |

A frequência de amostragem de 20 MHz corresponde à utilizada na geração dos sinais IEEE 802.11 OFDM. A taxa de reprodução de 100000 amostras/s foi configurada através do bloco Throttle para controlar a velocidade de execução dos ensaios.

Tendo em conta a modulação e a taxa de codificação utilizadas, obtivemos os seguintes comprimentos esperados para as tramas:

| Modulação | Taxa de codificação | Bits de dados por símbolo | Símbolos OFDM de dados | Amostras do PPDU |
|---|---|---:|---:|---:|
| BPSK | 1/2 | 24 | 511 | 41280 |
| 64-QAM | 3/4 | 216 | 57 | 4960 |

## 2. Resultados com 64-QAM

A gravação utilizada contém um total de 120784 amostras.

Começámos por testar diferentes limites fixos de encaminhamento e, posteriormente, ativámos o mecanismo adaptativo com margens de segurança de 400 e 200 amostras.

| Configuração | Tramas válidas | Amostras encaminhadas | Tempo de execução (s) |
|---|---:|---:|---:|
| Limite fixo - 43200 | 20/20 | 120224 | 1.27 |
| Limite fixo - 42000 | 20/20 | 120224 | 1.31 |
| Adaptativo +400 | 20/20 | 108402 | 1.27 |
| Adaptativo +200 | 1/20 | 104001 | 1.25 |

![Amostras encaminhadas com margem de 400](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/dynamic_frame/qam_adaptive_400_forwarding.png)

*Figura 1 - Número de amostras encaminhadas utilizando uma margem de segurança de 400 amostras.*

Com uma margem de 400 amostras, conseguimos reduzir o número de amostras encaminhadas de 120224 para 108402, mantendo a descodificação das 20 tramas.

Ao reduzir a margem para 200 amostras, conseguimos encaminhar ainda menos amostras. No entanto, apenas uma das 20 tramas foi descodificada corretamente.

![Resultados com margem de 200](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/dynamic_frame/qam_adaptive_200_decoding.png)

*Figura 2 - Resultados obtidos utilizando uma margem de segurança de 200 amostras.*

Apesar de terem sido detetados os 20 preâmbulos, a maioria das tramas não foi descodificada. Este resultado indica que a margem de 200 amostras não foi suficiente para garantir a descodificação nesta configuração.

A deteção inicial do preâmbulo não garante que todas as amostras necessárias à descodificação da trama sejam encaminhadas para os blocos seguintes.

## 3. Resultados com BPSK

Repetimos o mesmo procedimento utilizando a gravação BPSK, constituída por 850312 amostras.

| Configuração | Tramas válidas | Amostras encaminhadas | Tempo de execução (s) |
|---|---:|---:|---:|
| Limite fixo - 43200 | 20/20 | 846539 | 8.58 |
| Limite fixo - 42000 | 20/20 | 840000 | 10.02 |
| Limite fixo - 41680 | 20/20 | 833600 | 8.61 |
| Adaptativo +400 | 20/20 | 834201 | 9.06 |
| Adaptativo +200 | 18/20 | 830401 | 8.55 |

![Resultados BPSK com margem de 400](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/dynamic_frame/bpsk_adaptive_400_decoding.png)

*Figura 3 - Descodificação das 20 tramas BPSK utilizando o mecanismo adaptativo com uma margem de 400 amostras.*

Tal como nos testes com 64-QAM, conseguimos descodificar todas as tramas utilizando uma margem de 400 amostras.

No entanto, neste caso, verificámos que a utilização de um limite fixo de 41680 amostras permitiu encaminhar ligeiramente menos amostras do que o mecanismo adaptativo, mantendo igualmente as 20 tramas válidas.

Assim, para esta gravação BPSK, constituída por tramas com o mesmo comprimento e modulação, o mecanismo adaptativo não apresentou uma vantagem relativamente a um limite fixo ajustado ao comprimento das tramas.

## 4. Redução do número de amostras encaminhadas

Para quantificar a redução do número de amostras encaminhadas, utilizámos como referência o limite fixo original de 43200 amostras.

A redução percentual foi calculada através da expressão:

$$
R(\%)=\frac{N_{fixed}-N_{adaptive}}{N_{fixed}}\times100
$$

Nesta expressão, `N_fixed` e `N_adaptive` correspondem ao número total de amostras efetivamente encaminhadas durante cada ensaio, e não ao limite de encaminhamento configurado para cada trama.

| Modulação | Margem | Amostras poupadas | Redução | Tramas válidas |
|---|---:|---:|---:|---:|
| 64-QAM | 400 | 11822 | 9.83% | 20/20 |
| 64-QAM | 200 | 16223 | 13.49% | 1/20 |
| BPSK | 400 | 12338 | 1.46% | 20/20 |
| BPSK | 200 | 16138 | 1.91% | 18/20 |

Dos valores testados, a margem de 400 amostras apresentou o melhor compromisso entre a redução do número de amostras encaminhadas e a capacidade de descodificação.

Apesar de a margem de 200 amostras permitir uma maior redução, esta comprometeu a descodificação das tramas em ambas as modulações.

Verificámos também que a redução foi mais significativa em 64-QAM, uma vez que, para o mesmo payload, o comprimento destas tramas é consideravelmente inferior ao das tramas BPSK.

No entanto, a redução depende também da separação entre tramas, uma vez que a implementação original permite detetar novas tramas antes de atingir o limite máximo de encaminhamento.

## 5. Avaliação do mecanismo de feedback

Durante o teste com 64-QAM e uma margem de 400 amostras, registámos os seguintes resultados:

| Parâmetro | Valor |
|---|---:|
| Preâmbulos detetados | 20 |
| Mensagens de feedback recebidas | 20 |
| Dynamic Frames | 18 |
| Dynamic Stops | 18 |
| Invalid Feedback | 0 |
| Length Mismatches | 0 |

Estes resultados permitiram validar o funcionamento do mecanismo de feedback nas condições testadas.

Apesar de terem sido recebidas 20 mensagens de feedback, o limite adaptativo foi aplicado a 18 tramas, evidenciando que a receção de informação sobre o comprimento da trama não implica necessariamente a sua utilização imediata pelo bloco de sincronização.

Uma vez que o feedback é assíncrono e utiliza informação de tramas anteriormente processadas, não podemos garantir o mesmo comportamento quando recebemos tramas com diferentes comprimentos, modulações e taxas de codificação.

### Desempenho computacional

Relativamente aos tempos de execução, não observámos uma melhoria consistente com a utilização do mecanismo adaptativo.

Além disso, os tempos registados são condicionados pelo bloco Throttle e não realizámos medições da utilização do CPU.

Por este motivo, não podemos concluir que a redução do número de amostras encaminhadas se traduz numa melhoria do desempenho computacional.

## 6. Conclusão

Com este estudo, conseguimos demonstrar que é possível reduzir o número de amostras encaminhadas pelo bloco de sincronização sem comprometer a descodificação das tramas em determinadas condições.

Utilizando uma margem de 400 amostras, obtivemos uma redução de 9.83% em 64-QAM e de 1.46% em BPSK, mantendo a descodificação das 20 tramas em ambas as gravações.

No entanto, após analisarmos os resultados, decidimos não integrar este mecanismo na versão final do recetor.

Apesar da redução do número de amostras encaminhadas, não verificámos uma melhoria consistente do tempo de execução. Verificámos ainda que, no caso da gravação BPSK, um limite fixo ajustado permitiu obter resultados ligeiramente melhores em termos do número de amostras encaminhadas.

Para além disso, a dependência da informação de tramas anteriores pode comprometer a descodificação na receção de tráfego Wi-Fi real, onde o comprimento, a modulação e a taxa de codificação podem variar entre tramas consecutivas.

Assim, considerámos que as vantagens obtidas não justificavam a substituição do WiFi Sync Short original, tendo optado por manter a implementação original na versão final do recetor.

Este estudo permitiu identificar as vantagens e limitações de uma possível otimização do mecanismo de encaminhamento de amostras, fundamentando experimentalmente a decisão de não integrar a implementação adaptativa.

## 7. Dados experimentais

Os ficheiros CSV obtidos durante os testes encontram-se disponíveis em:

- [Resultados experimentais](https://github.com/Mariapeixoto12/SDR-project/tree/main/enhancements/adaptive_frame_length/results)

Alguns dos ensaios realizados:

- [64-QAM - Limite fixo de 43200 amostras](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/adaptive_frame_length/results/receiver_LS_20261205_220934_853290.csv)
- [64-QAM - Limite adaptativo com margem de 400 amostras](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/adaptive_frame_length/results/receiver_LS_20261205_221806_778240.csv)

Os ficheiros CSV contêm as estatísticas relativas às tramas descodificadas. As restantes informações, incluindo o número de amostras encaminhadas e as estatísticas do mecanismo adaptativo, encontram-se nos prints registados durante as experiências.

- [Imagens dos testes experimentais](https://github.com/Mariapeixoto12/SDR-project/tree/main/prints/dynamic_frame)

---

- [Consultar a implementação](Adaptive-Frame-Length-Implementation)
- [Implementação do recetor final](Final-Receiver-Implementation)