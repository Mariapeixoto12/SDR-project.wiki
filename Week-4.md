# Week 4 - Alinhamento dos símbolos e FFT

O **Sync Short** indica a zona onde começa a trama. Para aplicar a FFT, precisamos de saber exatamente quais são as 64 amostras úteis de cada símbolo. Se o recetor começar na posição errada, a janela pode misturar amostras de símbolos diferentes.

## Como encontrámos o início de um símbolo

O **Sync Long** compara o sinal com a sequência de treino longa conhecida. Este filtro adaptado produz picos quando as sequências se alinham. A autocorrelação da Week 1 dava um patamar durante o treino curto. Aqui interessa a posição dos picos, porque as duas repetições do treino longo estão separadas por 64 amostras.

No artigo, a equação (6) procura as posições de maior correlação. Na equação (7) somam-se 64 amostras à posição do último pico para avançar até ao fim da sequência longa. No módulo que usámos, `d_fir.filterN()` calcula a correlação e `search_frame_start()` procura o par de picos. [Código do Sync Long](https://github.com/bastibl/gr-ieee802-11/blob/ad0598e4a874f4b8e1f391a1e0323e80df2b34ff/lib/sync_long.cc)

Nos símbolos que se seguem, o Sync Long retira as 16 amostras de prefixo cíclico. O **Stream to Vector** agrupa as 64 amostras úteis de cada símbolo e a **FFT** transforma-as em 64 valores complexos, um por posição de frequência. Guardámos esses valores no **File Sink**. O **Complex to Mag** calcula a magnitude de cada um para o gráfico. [Circuito GNU Radio](https://github.com/Mariapeixoto12/SDR-project/blob/main/week4/WEEK4.grc)

![Autocorrelação e magnitude das subportadoras na gravação do canal 36](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/week4/week4.png)

No gráfico inferior, a magnitude baixa nas extremidades e no índice 32. Com `Shift = Yes`, essa posição corresponde à frequência central, que fica livre. O ficheiro da FFT tem **5 632 bytes**. Cada valor complexo ocupa 8 bytes, pelo que guardámos **5 632 ÷ (64 × 8) = 11 símbolos OFDM** com vetores completos. A descodificação dos dados vem nas semanas seguintes. [Saída binária da FFT](https://github.com/Mariapeixoto12/SDR-project/blob/main/week4/week4_fft_output.bin) · [Relatório da Week 4](https://github.com/Mariapeixoto12/SDR-project/blob/main/week4/WEEK4.md)
