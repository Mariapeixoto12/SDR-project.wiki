# Week 1 - Deteção de tramas por autocorrelação

Como é que o recetor encontra uma trama numa gravação de rádio? No início de uma trama 802.11a, o emissor repete dez vezes o mesmo padrão de 16 amostras. Procurámos essa repetição na gravação do canal 36.

## O sinal que procurámos

| Parâmetro a 20 MHz | Valor |
|---|---|
| Amostragem e tamanho da FFT | 20 milhões de amostras/s e 64 posições |
| Espaçamento entre subportadoras | 312,5 kHz |
| Subportadoras ativas | 48 de dados e 4 pilotos |
| Símbolo OFDM de dados | 64 amostras úteis (3,2 µs) e 16 de prefixo cíclico (0,8 µs) |

Com a frequência centrada em zero, as subportadoras ativas vão de −26 a −1 e de +1 a +26. Os pilotos ocupam −21, −7, +7 e +21. A posição central fica livre para evitar transmitir em DC e as 11 posições nas extremidades servem de guarda.

O treino curto ocupa 160 amostras (8 µs). Segue-se o treino longo, com 32 amostras de guarda e duas sequências iguais de 64 amostras (mais 8 µs). Só depois vem o símbolo SIGNAL, que ocupa 4 µs e indica como interpretar os dados.

## O que medimos

No circuito, atrasámos o sinal 16 amostras, conjugámos a cópia e multiplicámo-la pelo sinal original. Um filtro FIR soma esses produtos ao longo de uma janela de `NWin` amostras. Num segundo ramo, somámos a potência na mesma janela. Dividir a magnitude da primeira soma pela segunda permite reconhecer a repetição mesmo que a amplitude da gravação mude. [Circuito GNU Radio](https://github.com/Mariapeixoto12/SDR-project/blob/main/week1/week1_frame_detection.grc)

![Potência da gravação e autocorrelação no mesmo excerto com janelas de 16, 48 e 96 amostras](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/experiments/compare_windows.png)

| Janela | Maior intervalo seguido acima de 0,75 | Máximo |
|---:|---:|---:|
| 16 amostras | 6,80 µs | 1,023 |
| 48 amostras | 5,95 µs | 1,004 |
| 96 amostras | 5,95 µs | 1,001 |

Usámos o mesmo excerto de 45 µs nos três casos. A janela de 16 responde depressa, mas a curva oscila mais. Com 48 e 96, a curva fica mais suave e demora mais a subir. A linha de 0,75 serviu para comparar a duração dos patamares. Os valores ligeiramente acima de 1 são possíveis porque a normalização usa a potência do ramo sem atraso. [Cálculo e gráfico](https://github.com/Mariapeixoto12/SDR-project/blob/main/experiments/compare_windows.py)

O patamar dá ao recetor uma posição candidata para o início de uma trama. Na semana seguinte, o **Sync Short** assinala a deteção com a etiqueta `wifi_start`. Uma etiqueta fica associada a uma posição do fluxo. Mais à frente, o **Sync Long** volta a marcar o início no fluxo alinhado e o equalizador indica o comprimento e a codificação da trama. [Relatório da Week 1](https://github.com/Mariapeixoto12/SDR-project/blob/main/week1/WEEK1.md)
