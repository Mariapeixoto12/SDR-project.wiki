# Packet Delivery Ratio

O PDR é a percentagem de tramas enviadas que o recetor consegue recuperar. Se enviarmos 20 e 7 passarem na verificação de CRC do WiFi Decode MAC, o PDR é `7 ÷ 20 × 100 = 35%`.

## De onde partimos

O circuito de partida lê a gravação da Week 5 e usa o **Channel Model** para lhe acrescentar ruído. Na configuração guardada, usa STA, tem **Noise Voltage = 0,60** e abre os gráficos do GNU Radio. Na cópia para o PDR, mantivemos a cadeia de receção e trocámos a entrada por uma gravação com um número conhecido de tramas. Passámos a escolher o **SNR em dB** e acrescentámos a conta do PDR no contador à saída do **WiFi Decode MAC**. [Circuito de partida](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/equalizer_performance/noise/equalizer_noise_comparison.grc)

## Primeiro ensaio

O controlo usa `64qam_referencia.bin`, uma gravação de dez tramas 64-QAM guardada junto do circuito, em `enhancements/pdr_analysis/`. Com `awgn_on = False`, o Channel Model acrescenta zero ruído. O File Source lê o ficheiro uma vez. Ao correr com **F6**, o circuito termina sozinho e mostra `PDR: 10/10 = 100.0%` na consola. O contador escreve uma linha no CSV por cada trama que passou o CRC, por isso o CSV do controlo tem dez linhas de dados. [Circuito do PDR](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/pdr_analysis.grc) · [Gravação do controlo](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/64qam_referencia.bin) · [CSV das dez tramas](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/results/controlo_10_tramas.csv)

![Consola do GNU Radio no controlo sem ruído, 10 tramas válidas](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/enhancements/pdr_analysis/results/controlo_consola.png)

O GNU Radio Companion gera o `pdr_analysis.py` a partir do circuito quando usamos **F5** ou **F6**. Aproveitámos o bloco Python que já registava as tramas e acrescentámos a conta do PDR. Ao correr o circuito, esse bloco guarda um CSV em `results/` e escreve o PDR na consola. O script à parte `gerar_graficos.py` lê as tabelas com os resultados de várias execuções e desenha os gráficos. [Python gerado pelo GNU Radio](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/pdr_analysis.py) · [Script dos gráficos](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/gerar_graficos.py)

## Comparação de modulações

O Controlled Frame Generator gerou gravações de 20 tramas com 100 bytes de payload. A contagem à saída do transmissor OFDM foi confirmada pelas etiquetas `packet_len`. As tramas recebidas foram comparadas com as enviadas e cada uma foi contada uma vez. Sem ruído, chegaram as 20 tramas em todas as modulações. O controlo adicional com 64-QAM e 1500 bytes também deu 20/20. [Circuito do gerador](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/wifi_loopback.grc)

Medimos a potência do sinal enquanto havia uma trama. A partir dessa potência, calculámos quanto ruído era preciso acrescentar para cada valor de SNR. Confirmámos o valor comparando o sinal antes e depois de acrescentar ruído. O gráfico usa o SNR que pedimos ao canal. O `Mean SNR` da consola é o valor que o recetor estima a partir das tramas que conseguiu receber. Usámos LS para toda a comparação de modulações.

Nos valores de SNR ensaiados, o primeiro resultado de 20/20 foi a 7 dB em BPSK, 10 dB em QPSK, 16 dB em 16-QAM e 22 dB em 64-QAM. As taxas de codificação usadas estão na legenda. [Dados das medições](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/results/pdr_20_tramas.csv)

![PDR em função do SNR para as quatro modulações](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/enhancements/pdr_analysis/results/pdr_20_tramas.png)

## Comparação de equalizadores

Para cada valor de SNR, corremos a mesma gravação de 20 tramas 64-QAM 2/3 com cada equalizador. Deixámos o campo `Seed` com o valor que vinha no circuito, 42. Esse valor faz o GNU Radio gerar a mesma sequência de ruído quando repetimos o ensaio, para os quatro equalizadores receberem o mesmo sinal com ruído. A tabela mostra quantas das 20 tramas passaram na verificação de CRC. [Dados das medições](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/results/pdr_equalizadores.csv)

| SNR alvo | LS | LMS | COMB | STA |
|---|---:|---:|---:|---:|
| 18 dB | 0 | 0 | 12 | 11 |
| 19 dB | 7 | 5 | 18 | 17 |
| 20 dB | 17 | 12 | 20 | 18 |
| 22 dB | 20 | 18 | 20 | 20 |

A 18 dB, fizemos os quatro ensaios. O LS e o LMS deram 0/20, o COMB 12/20 e o STA 11/20. O COMB foi o primeiro a recuperar as 20 tramas, a 20 dB. Testámos 20 tramas com uma sequência de ruído em cada ponto.

As capturas da consola mostram a repetição do ensaio com 64-QAM a 19 dB. Chegaram [7/20 com LS](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/results/ls_19db_consola.png) e [18/20 com COMB](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/results/comb_19db_consola.png).

![Comparação de PDR para 64-QAM com quatro equalizadores](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/enhancements/pdr_analysis/results/pdr_equalizadores.png)

O programa [gerar_graficos.py](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/gerar_graficos.py) lê os dois CSV de medições e volta a criar os dois gráficos com `python gerar_graficos.py` na pasta do ensaio.

## O que concluímos para o recetor final

O circuito final mantém a mesma sequência de sincronização, FFT de 64 pontos, equalização e validação pelo CRC. A entrada passa a ser o Pluto e o equalizador pode ser escolhido durante a execução. Na simulação com LS, 64-QAM 2/3 precisou de um SNR mais alto do que as outras combinações de modulação e codificação para receber as 20 tramas. No ensaio a 19 dB, o COMB recuperou 18 de 20 tramas em 64-QAM, o STA 17, o LS 7 e o LMS 5. Isto justifica ter a seleção de equalizador disponível no recetor final.

As medições comparam uma gravação de 20 tramas e uma realização de ruído por ponto. Os valores do gráfico aplicam-se ao canal simulado. No ensaio final pelo ar, contamos as tramas válidas e observamos o SNR estimado pelo recetor. Para calcular PDR pelo ar, também precisaríamos do número de tramas transmitidas. [Circuito final](https://github.com/Mariapeixoto12/SDR-project/blob/main/final_version/week8_final_pluto.grc) · [Resultados pelo ar](Final-Receiver-Results)

## Repetir o ensaio de 19 dB

1. No **File Source**, selecionar [`signals/64qam_100bytes_20.bin`](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/signals/64qam_100bytes_20.bin). Colocar `tramas_enviadas = 20` e `signal_power = 0.986888735`.
2. Colocar `awgn_on = True` e `snr_db = 19`. O Channel Model calcula a amplitude do ruído para esse SNR. Correr com **F6**. Com LS, a consola deu `PDR: 7/20 = 35.0%`.
3. Para testar COMB, colocar `ieee802_11.COMB` no algoritmo do **WiFi Frame Equalizer** e escrever `"COMB"` no campo **Equalizer** do contador para que o CSV tenha o nome certo. O ensaio deu `PDR: 18/20 = 90.0%`.

Para trocar a modulação, selecionar a gravação correspondente na pasta `signals` e copiar a sua potência. [Gravações e potências](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/results/sinais_20_tramas.csv)
