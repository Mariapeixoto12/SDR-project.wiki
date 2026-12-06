
## Objetivo

Após a validação da versão Upgraded, desenvolvemos uma nova versão do recetor com o objetivo de reduzir a carga computacional, melhorar a normalização da autocorrelação e automatizar a análise das tramas recebidas.

Nesta versão, para além da receção e descodificação das tramas, passámos a recolher estatísticas automaticamente e a exportar os resultados para ficheiros CSV.

## Circuito

![Circuito da versão Optimized](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/week8/optimized/flowgraph_op.png)

*Figura 1 - Circuito da versão Optimized.*

- [GNU Radio Flowgraph](https://github.com/Mariapeixoto12/SDR-project/blob/main/week8/optimized/week8_optimized.grc)
- [Código Python](https://github.com/Mariapeixoto12/SDR-project/blob/main/week8/optimized/WEEK8_OPTIMIZED.py)
- [MAC Frame Counter](https://github.com/Mariapeixoto12/SDR-project/blob/main/week8/optimized/WEEK8_OPTIMIZED_epy_block_0.py)
- [Programa de análise](https://github.com/Mariapeixoto12/SDR-project/blob/main/week8/optimized/analyze_results.py)

## Alterações introduzidas

Nesta versão, desativámos blocos de visualização e reduzimos a quantidade de informação apresentada no terminal, com o objetivo de diminuir a carga de processamento.

### Normalização da autocorrelação

Alterámos a normalização da autocorrelação, passando a considerar a potência das duas janelas de amostras utilizadas no cálculo da correlação.

A métrica de deteção passou a ser dada por:

$$
M[n]=\frac{|P[n]|}{\sqrt{R[n]R[n-16]}+\varepsilon}
$$

em que:

- $P[n]$ corresponde à autocorrelação complexa;
- $R[n]$ e $R[n-16]$ correspondem às somas da potência das duas janelas;
- $\varepsilon=10^{-8}$ evita a divisão por zero.

Esta normalização permite obter uma métrica menos dependente das diferenças de potência entre as duas janelas, idealmente limitada entre 0 e 1.

Nesta etapa, utilizámos blocos Moving Average para calcular as somas da autocorrelação e da potência.

### Monitorização dos resultados

Melhorámos também o bloco `MAC Frame Counter`, que passou a apresentar:

- Número de tramas válidas.
- Tempo de execução e taxa de receção.
- SNR médio.
- CFO médio e CFO absoluto médio.
- Distribuição das modulações.
- Tipos e subtipos MAC.

Os resultados individuais de cada trama passaram a ser guardados automaticamente em ficheiros CSV para posterior análise.

## Configuração experimental

Tal como na versão anterior, utilizámos uma rede Wi-Fi no canal 6 da banda de 2,4 GHz.

```powershell
netsh wlan show interfaces
```

![Configuração da rede Wi-Fi](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/week8/optimized/hotspot_configuration_optimized.png)

*Figura 2 - Configuração da rede Wi-Fi utilizada na validação da versão Optimized.*

| Parâmetro | Valor |
|---|---|
| Fonte | ADALM-Pluto |
| Frequência central | 2437 MHz |
| Canal Wi-Fi | 6 |
| Sample Rate configurado | 20 MS/s |
| RF Bandwidth | 20 MHz |
| Buffer Size | 262144 |
| NWin | 48 amostras |
| Threshold | 0,8 |
| Min Plateau | 16 amostras |
| Sync Length | 320 amostras |
| Input Delay do Sync Long | 320 amostras |
| Equalizador | LMS |

Relativamente à versão Upgraded, aumentámos também o tamanho do buffer de 32768 para 262144 amostras, procurando reduzir as limitações associadas à aquisição.

## Validação experimental

Durante a execução, o recetor apresentou automaticamente estatísticas acumuladas relativas às tramas descodificadas.

![Estatísticas durante a execução](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/week8/optimized/receiver_statistics.png)

*Figura 3 - Estatísticas apresentadas durante a execução.*

Após terminar a execução, foi apresentado um resumo final dos resultados.

![Estatísticas finais](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/week8/optimized/final_statistics.png)

*Figura 4 - Estatísticas finais da execução.*

| Parâmetro | Resultado |
|---|---:|
| Equalizador | LMS |
| Tramas válidas | 65 |
| Tempo de execução | 31,94 s |
| Tempo até à última trama | 31,094 s |
| Taxa média de receção | 2,04 tramas/s |
| SNR médio | 22,37 dB |
| CFO médio | 2017,66 Hz |
| CFO absoluto médio | 8776,59 Hz |

Os resultados desta execução foram guardados no seguinte ficheiro:

[receiver_LMS_20261206_124922_036310.csv](https://github.com/Mariapeixoto12/SDR-project/blob/main/week8/optimized/results/receiver_LMS_20261206_124922_036310.csv)

## Análise dos resultados

Para analisar os resultados guardados nos ficheiros CSV, desenvolvemos o programa `analyze_results.py`, que permite gerar automaticamente os gráficos.

```powershell
python week8/optimized/analyze_results.py
```

Por defeito, o programa analisa o ficheiro CSV mais recente. Também é possível indicar diretamente o ficheiro pretendido.

```powershell
python week8/optimized/analyze_results.py week8/optimized/results/receiver_LMS_20261206_124922_036310.csv
```

### Evolução do SNR

![SNR](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/week8/optimized/results/plots/receiver_LMS_20261206_124922_036310/snr_evolution.png)

*Figura 5 - Evolução temporal do SNR.*

O SNR apresentou valores entre 9,20 e 32,62 dB, com uma média de 22,37 dB e um desvio-padrão de 6,56 dB.

Esta variação mostra que as tramas foram descodificadas em diferentes condições de receção, o que é expectável na presença de tráfego Wi-Fi real.

Os valores apresentados correspondem ao SNR estimado para cada trama válida e não a uma medição contínua das condições do canal.

### Evolução do CFO

![CFO](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/week8/optimized/results/plots/receiver_LMS_20261206_124922_036310/cfo_evolution.png)

*Figura 6 - Evolução temporal do CFO.*

![CFO absoluto](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/week8/optimized/results/plots/receiver_LMS_20261206_124922_036310/absolute_cfo_evolution.png)

*Figura 7 - Evolução temporal do CFO absoluto.*

Verificámos a existência de desvios de frequência positivos e negativos, tendo sido obtido um CFO médio de aproximadamente 2,02 kHz.

O CFO absoluto médio foi de 8,78 kHz, mostrando que a média simples não representa adequadamente a magnitude dos desvios, uma vez que os valores positivos e negativos se compensam parcialmente.

Apesar destes desvios, conseguimos descodificar as tramas, confirmando o funcionamento da cadeia de sincronização.

Os valores apresentados correspondem ao CFO estimado pelo recetor e não ao desvio residual após a correção.

### Número acumulado de tramas

![Tramas acumuladas](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/week8/optimized/results/plots/receiver_LMS_20261206_124922_036310/cumulative_frames.png)

*Figura 8 - Número acumulado de tramas válidas.*

Foram descodificadas 65 tramas válidas, tendo-se observado uma receção não uniforme ao longo do tempo.

Entre os 15 e os 18 segundos, foram contabilizadas 29 tramas, correspondentes a aproximadamente 45% do total.

Este comportamento pode estar associado à variação do tráfego Wi-Fi e às limitações na aquisição das amostras.

### Distribuição das modulações

![Modulações](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/week8/optimized/results/plots/receiver_LMS_20261206_124922_036310/modulation_distribution.png)

*Figura 9 - Distribuição das modulações.*

| Modulação | Tramas válidas |
|---|---:|
| BPSK | 24 |
| QPSK | 5 |
| 16-QAM | 36 |
| 64-QAM | 0 |

A modulação predominante foi 16-QAM, representando aproximadamente 55% das tramas descodificadas.

A ausência de tramas 64-QAM não significa que o recetor não consiga descodificar esta modulação, uma vez que não controlámos as características das tramas transmitidas.

### Distribuição dos tipos e subtipos MAC

![Tipos MAC](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/week8/optimized/results/plots/receiver_LMS_20261206_124922_036310/frame_type_distribution.png)

*Figura 10 - Distribuição dos tipos MAC.*

![Subtipos MAC](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/week8/optimized/results/plots/receiver_LMS_20261206_124922_036310/frame_subtype_distribution.png)

*Figura 11 - Distribuição dos subtipos MAC.*

| Tipo MAC | Subtipo | Tramas válidas |
|---|---|---:|
| Control | ACK | 30 |
| Control | RTS | 21 |
| Control | Block ACK | 2 |
| Control | CF-End | 1 |
| Data | QoS Null | 11 |

Foram identificadas 54 tramas de controlo e 11 tramas de dados.

A predominância de tramas ACK e RTS evidencia a presença de mecanismos de confirmação da receção e de controlo de acesso ao meio no tráfego observado.

A identificação destes subtipos permitiu validar também a interpretação da informação presente no cabeçalho MAC.

### SNR por modulação

![SNR por modulação](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/week8/optimized/results/plots/receiver_LMS_20261206_124922_036310/snr_by_modulation.png)

*Figura 12 - Distribuição do SNR por modulação.*

| Modulação | Tramas válidas | SNR médio (dB) |
|---|---:|---:|
| BPSK | 24 | 17,35 |
| QPSK | 5 | 31,11 |
| 16-QAM | 36 | 24,49 |

As tramas BPSK apresentaram, em média, valores de SNR inferiores, o que é consistente com a maior robustez desta modulação.

Neste ensaio, as tramas QPSK apresentaram o SNR médio mais elevado. No entanto, foram descodificadas apenas cinco tramas com esta modulação.

Como não controlámos as condições de transmissão, estes resultados não permitem determinar os requisitos mínimos de SNR de cada modulação nem comparar diretamente o seu desempenho.

## Conclusão

Conseguimos validar o funcionamento da versão Optimized e automatizar a recolha, exportação e análise dos resultados experimentais.

A introdução da normalização simétrica e a redução das visualizações tiveram como objetivo melhorar o funcionamento do recetor. No entanto, a receção de tráfego Wi-Fi real não permitiu determinar se estas alterações resultaram numa melhoria da eficiência computacional.

Nos testes controlados realizados posteriormente, identificámos problemas de estabilidade numérica associados aos blocos Moving Average, o que motivou a sua substituição por filtros FIR na versão final.

A comparação quantitativa das diferentes versões encontra-se disponível em [Receiver Performance Comparison](Week-8-Receiver-Comparison).

## Referências

- [An IEEE 802.11a/g/p OFDM Receiver for GNU Radio - Bloessl et al.](https://doi.org/10.1145/2491246.2491248)
- [gr-ieee802-11](https://github.com/bastibl/gr-ieee802-11)

## Utilização de IA

O ChatGPT foi utilizado como apoio na organização da documentação e na resolução de problemas durante o desenvolvimento.