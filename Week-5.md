# Week 5 - Correção da fase

Queríamos perceber como o **WiFi Frame Equalizer** corrige uma constelação rodada. Na gravação real das semanas anteriores, víamos o ângulo estimado pelo recetor, mas faltava-nos um valor de referência para saber se tinha acertado. Por isso, fizemos dois ensaios com as mesmas amostras e introduzimos nós próprios a rotação.

## Como criámos a referência

No exemplo **WiFi Loopback** gerámos tramas BPSK. Ligámos um **File Sink** à saída do **Packet Pad2**, antes do canal que acrescenta ruído. O Packet Pad2 acrescenta amostras a zero antes de cada trama. Ao gravar antes do canal, conseguimos repetir a experiência com o mesmo sinal de partida. No **File Source** passámos a ler esse ficheiro desde a primeira amostra. [Montagem da captura](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/week5/captura_referencia.png) · [Sinal de referência](https://github.com/Mariapeixoto12/SDR-project/blob/main/week5/week5_referencia.bin)

## O que o recetor mediu

Entre a FFT e o equalizador colocámos um **Fast Multiply Const**. A constante `1` deixa a fase como estava. A segunda constante, `cos(20°) + j·sin(20°)`, roda todas as subportadoras em +20° sem alterar a sua magnitude.

| Rotação introduzida | Constante | Ângulo estimado pelo recetor (`beta`) |
|---:|---|---:|
| 0° | `1` | `3.32614e-08 rad` ≈ 0° |
| +20° | `0.9396926208+0.3420201433j` | `0.349066 rad` ≈ +20° |

Os quatro **pilotos** são subportadoras cujos valores o recetor conhece. O equalizador compara os pilotos recebidos com o que esperava, estima a rotação comum e multiplica cada uma das 64 posições por `exp(−j·beta)`. A etiqueta `beta` que lemos na consola corresponde à estimativa no símbolo SIGNAL. Em cada execução vimos o mesmo valor em 24 tramas da gravação. [Cálculo de beta](https://github.com/bastibl/gr-ieee802-11/blob/ad0598e4a874f4b8e1f391a1e0323e80df2b34ff/lib/frame_equalizer_impl.cc#L168-L178) · [Aplicação da correção](https://github.com/bastibl/gr-ieee802-11/blob/ad0598e4a874f4b8e1f391a1e0323e80df2b34ff/lib/frame_equalizer_impl.cc#L199-L202) · [Leitura da consola a +20°](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/week5/beta_20graus.png)

![Constelações à entrada e à saída do equalizador com uma rotação introduzida de +20°](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/week5/constelacao_entrada_saida_20graus.png)

Na entrada, o grupo da direita tem componente real próxima de 8,3 e imaginária próxima de 3,0. A sua inclinação dá cerca de 20°. Na saída, os dois grupos BPSK voltam ao eixo real, perto de −1 e +1. Os gráficos usam escalas diferentes. O alinhamento e a amplitude finais mostram o efeito conjunto da correção de fase e da equalização.

Para observar só os dados à entrada, saltámos os dois símbolos de treino e o SIGNAL com **Skip Head**. O **Head** selecionou o primeiro símbolo de dados e o **OFDM Serializer** extraiu as suas 48 subportadoras de dados. Deixou de aparecer o ponto na origem que víamos quando mostrávamos as 64 posições da FFT. [Captura com as 48 subportadoras](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/week5/constelacao_48_entrada.png) · [Circuito GNU Radio](https://github.com/Mariapeixoto12/SDR-project/blob/main/week5/WEEK5.grc) · [Relatório da Week 5](https://github.com/Mariapeixoto12/SDR-project/blob/main/week5/RESULTADOS.md)
