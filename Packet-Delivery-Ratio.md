# Packet Delivery Ratio

O PDR é a percentagem de tramas enviadas que o recetor consegue recuperar. Se enviarmos 20 e 7 passarem na verificação de CRC do WiFi Decode MAC, o PDR é `7 ÷ 20 × 100 = 35%`.

## De onde partimos

Partimos do circuito usado para comparar os equalizadores com ruído. Nesta cópia, o File Source lê uma gravação com um número conhecido de tramas e o **Channel Model** acrescenta ruído calibrado. O contador recebe as tramas à saída do **WiFi Decode MAC**, depois da verificação do CRC. [Circuito de partida](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/equalizer_performance/noise/equalizer_noise_comparison.grc)

## Primeiro ensaio

O [circuito do PDR](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/pdr_analysis.grc) lê uma [gravação de 10 tramas 64-QAM](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/64qam_referencia.bin) uma vez. Ao carregar em **F6**, o circuito termina no fim do ficheiro e escreve `PDR: 10/10 = 100.0%` na consola com `awgn_on = False`. O [CSV desta execução](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/results/controlo_10_tramas.csv) tem uma linha por trama recuperada.

![Consola do GNU Radio no controlo sem ruído, 10 tramas válidas](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/enhancements/pdr_analysis/results/controlo_consola.png)

Para executar o [Python gerado pelo GNU Radio](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/pdr_analysis.py), abrir a pasta do ensaio no Radioconda Prompt e correr `python pdr_analysis.py`. Cada execução mostra a contagem na consola. O gráfico abaixo junta os resultados de várias execuções. Se o CSV aparecer todo na coluna A no Excel, importá-lo em **Dados → De Texto/CSV** e escolher **Vírgula** como separador.

## Comparação de modulações

O Controlled Frame Generator gerou gravações de 20 tramas com 100 bytes de payload. A contagem à saída do transmissor OFDM foi confirmada pelas etiquetas `packet_len`. As tramas recebidas foram comparadas com as enviadas e cada uma foi contada uma vez. Sem ruído, chegaram as 20 tramas em todas as modulações. O controlo adicional com 64-QAM e 1500 bytes também deu 20/20. [Circuito do gerador](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/wifi_loopback.grc)

Para ajustar o Channel Model, foi medida a potência do sinal na parte ativa das tramas. A potência do ruído foi calculada pela diferença entre as amostras à saída do canal com e sem ruído. O SNR medido ficou a menos de 0,05 dB do alvo, que é o valor usado no gráfico. O `Mean SNR` da consola é a estimativa interna do recetor a partir das tramas recebidas. Foi usada a semente 42 e o equalizador LS para comparar as modulações.

Nos valores de SNR ensaiados, o primeiro resultado de 20/20 foi a 7 dB em BPSK, 10 dB em QPSK, 16 dB em 16-QAM e 22 dB em 64-QAM. As taxas de codificação usadas estão na legenda. [Dados das medições](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/results/pdr_20_tramas.csv)

![PDR em função do SNR para as quatro modulações](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/enhancements/pdr_analysis/results/pdr_20_tramas.png)

## Comparação de equalizadores

Foi repetido o ensaio com a mesma gravação de 64-QAM 2/3 e as mesmas amostras de ruído para cada SNR. A tabela mostra quantas das 20 tramas passaram na verificação de CRC. [Dados das medições](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/results/pdr_equalizadores.csv)

| SNR alvo | LS | LMS | COMB | STA |
|---|---:|---:|---:|---:|
| 18 dB | 0 | 0 | 12 | 11 |
| 19 dB | 7 | 5 | 18 | 17 |
| 20 dB | 17 | 12 | 20 | 18 |
| 22 dB | 20 | 18 | 20 | 20 |

O COMB foi o primeiro dos quatro a recuperar as 20 tramas, a 20 dB. Cada ponto usa 20 tramas e uma realização de ruído.

As capturas da consola mostram a repetição do ensaio com 64-QAM a 19 dB. Chegaram [7/20 com LS](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/results/ls_19db_consola.png) e [18/20 com COMB](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/results/comb_19db_consola.png).

![Comparação de PDR para 64-QAM com quatro equalizadores](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/enhancements/pdr_analysis/results/pdr_equalizadores.png)

O programa [gerar_graficos.py](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/gerar_graficos.py) lê os dois CSV de medições e volta a criar os dois gráficos com `python gerar_graficos.py` na pasta do ensaio.

## O que concluímos para o recetor final

O circuito final mantém a mesma sequência de sincronização, FFT de 64 pontos, equalização e validação pelo CRC. A entrada passa a ser o Pluto e o equalizador pode ser escolhido durante a execução. Na simulação com LS, 64-QAM 2/3 precisou de um SNR mais alto do que as outras combinações de modulação e codificação para receber as 20 tramas. No ensaio a 19 dB, o COMB recuperou 18 de 20 tramas em 64-QAM, o STA 17, o LS 7 e o LMS 5. Isto justifica ter a seleção de equalizador disponível no recetor final.

As medições comparam uma gravação de 20 tramas e uma realização de ruído por ponto. Os valores do gráfico aplicam-se ao canal simulado. No ensaio final pelo ar, contamos as tramas válidas e observamos o SNR estimado pelo recetor. Para calcular PDR pelo ar, também precisaríamos do número de tramas transmitidas. [Circuito final](https://github.com/Mariapeixoto12/SDR-project/blob/main/final_version/week8_final_pluto.grc) · [Resultados pelo ar](Final-Receiver-Results)

## Repetir o ensaio de 19 dB

1. No **File Source**, selecionar [`signals/64qam_100bytes_20.bin`](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/signals/64qam_100bytes_20.bin). Colocar `tramas_enviadas = 20` e `signal_power = 0.986888735`.
2. Colocar `awgn_on = True` e `snr_db = 19`. Correr com **F6**. Com LS, a consola deu `PDR: 7/20 = 35.0%`.
3. Para testar COMB, colocar `ieee802_11.COMB` no algoritmo do **WiFi Frame Equalizer** e escrever `"COMB"` no campo **Equalizer** do contador para que o CSV tenha o nome certo. O ensaio deu `PDR: 18/20 = 90.0%`.

Para trocar a modulação, selecionar a gravação correspondente na pasta `signals` e copiar a sua potência. [Gravações e potências](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/pdr_analysis/results/sinais_20_tramas.csv)
