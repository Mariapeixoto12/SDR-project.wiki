## 1. Introdução

A versão final do recetor permite receber e descodificar tramas IEEE 802.11 OFDM através do ADALM-Pluto, integrando os principais melhoramentos desenvolvidos ao longo do projeto.

Para além da descodificação das tramas MAC, permite selecionar o equalizador durante a execução, monitorizar as estatísticas de receção e exportar os resultados para ficheiros CSV.

## 2. Arquitetura do recetor

A arquitetura final é constituída pelas seguintes etapas:

ADALM-Pluto Source → Sync Short → Sync Long → FFT → Frame Equalizer → MAC Decoder → MAC Frame Counter

Relativamente à implementação inicial, foram introduzidas as seguintes alterações:

- Normalização simétrica da autocorrelação.
- Utilização de filtros FIR para o cálculo das somas da autocorrelação e da potência.
- Redução do Sync Length e do Delay de 320 para 240 amostras, melhorando a descodificação de tramas consecutivas.
- Seleção dinâmica do algoritmo de equalização.
- Monitorização das estatísticas de receção e exportação automática dos resultados.
- Geração automática de gráficos através de um script Python.
- Desativação de visualizações desnecessárias para reduzir a carga de processamento.

Optámos por manter o WiFi Sync Short original, uma vez que os resultados obtidos com o mecanismo adaptativo do comprimento das tramas não justificaram a sua integração na versão final.

## 3. Configuração

| Parâmetro | Valor |
|---|---|
| Sample Rate | 20 MS/s |
| Frequência central | 2,437 GHz (canal 6) |
| RF Bandwidth | 20 MHz |
| Pluto Buffer Size | 262144 |
| Gain Mode | Slow Attack |
| NWin | 48 amostras |
| Atraso da autocorrelação | 16 amostras |
| Threshold | 0,8 |
| Minimum Plateau | 16 amostras |
| Sync Long / Input Delay | 240 amostras |
| Equalizador inicial | STA |
| Intervalo de apresentação das estatísticas | 5 s |

A frequência central pode ser ajustada de acordo com o canal Wi-Fi que pretendemos analisar.

Definimos o STA como equalizador inicial, mantendo a possibilidade de selecionar LS, LMS, COMB ou STA durante a execução.

A configuração de 240 amostras foi selecionada com base nos resultados do estudo de tramas consecutivas, no qual obtivemos uma melhoria do PDR de 5% para 100% para um intervalo de 10,05 µs.

## 4. Ficheiros

| Ficheiro | Descrição |
|---|---|
| `week8_final_pluto.grc` | Circuito final GNU Radio |
| `week8_final_pluto.py` | Código Python gerado pelo GNU Radio |
| `week8_final_pluto_epy_block_0.py` | MAC Frame Counter |
| `analyze_results.py` | Análise dos resultados e geração dos gráficos |
| `results/` | Ficheiros CSV e gráficos experimentais |

[Código-fonte](https://github.com/Mariapeixoto12/SDR-project/tree/main/final_version)

## 5. Execução do recetor

### Requisitos

- GNU Radio com QT GUI.
- Módulo gr-ieee802-11.
- Suporte IIO para ADALM-Pluto.
- ADALM-Pluto e antena de receção.
- Python com pandas e matplotlib.

### Identificação do ADALM-Pluto

```bash
iio_info -s
```

O URI obtido deve ser colocado no bloco PlutoSDR Source.

### Identificação do canal Wi-Fi

```powershell
netsh wlan show interfaces
```

| Canal | Frequência (Hz) |
|---|---:|
| 1 | 2412000000 |
| 6 | 2437000000 |
| 11 | 2462000000 |

A frequência deve ser configurada nos blocos PlutoSDR Source e WiFi Frame Equalizer.

### Execução

1. Abrir `final_version/week8_final_pluto.grc`.
2. Configurar o URI e a frequência.
3. Gerar o código Python (F5).
4. Executar o circuito (F6).
5. Selecionar o equalizador pretendido.
6. Terminar normalmente a execução.

Sempre que alteramos o equalizador, as estatísticas são reiniciadas e é criado um novo ficheiro CSV.

### Visualização das tramas no Wireshark

Para visualizar as tramas descodificadas no Wireshark, utilizámos uma ligação temporária entre a saída do WiFi Decode MAC e um bloco Socket PDU.

Numa cópia do circuito final, configurar:

| Parâmetro | Valor |
|---|---|
| Socket Mode | UDP Client |
| Endereço | 127.0.0.1 |
| Porta | 5556 |
| Encapsulamento no Wireshark | wlan_withoutfcs |

No Wireshark, abrir o UDP Listener, configurar a porta e o encapsulamento, iniciar a captura e executar o recetor.

O FCS já foi verificado e retirado pelo WiFi Decode MAC. Esta ligação permite observar as tramas descodificadas sem alterar as etapas de aquisição, sincronização e equalização do recetor.

[Resultados da receção em direto](Final-Receiver-Results#receção-em-direto-no-wireshark)

## 6. Geração dos resultados e gráficos

A partir da pasta principal do projeto, executar:

```bash
python final_version/analyze_results.py
```

Por defeito, é analisado o ficheiro CSV mais recente. Para analisar um ficheiro específico:

```bash
python final_version/analyze_results.py caminho_do_ficheiro.csv
```

O script gera os seguintes gráficos:

- Evolução do SNR.
- Evolução do CFO e do CFO absoluto.
- Número acumulado de tramas válidas.
- Distribuição das modulações.
- Distribuição dos tipos e subtipos MAC.
- Distribuição do SNR por modulação.

É também gerado um ficheiro `summary.csv` com o resumo estatístico dos resultados.

## 7. Melhoramentos e estudos desenvolvidos

- [Controlled Frame Generation and Synchronization Reliability](Controlled-Frame-Generation-and-Synchronization-Reliability)
- [Channel Equalization Performance](Channel-Equalization-Performance)
- [Packet Delivery Ratio](Packet-Delivery-Ratio)
- [Adaptive Frame Length Processing](Adaptive-Frame-Length-Processing)
- [Consecutive Frame Detection](Consecutive-Frame-Detection)
- [Runtime Equalizer Selection](Runtime-Equalizer-Selection)

## 8. Limitações

Apesar dos melhoramentos introduzidos, continuam a verificar-se algumas limitações:

- Ocorrência de overflows durante a aquisição das amostras com o ADALM-Pluto.
- Impossibilidade de calcular o PDR durante a receção de tráfego Wi-Fi real, uma vez que o número de tramas transmitidas é desconhecido.
- Dificuldade na descodificação de tramas consecutivas para intervalos de 5,05 µs, mesmo após a alteração da sincronização.
- Possibilidade de algumas tramas ainda em processamento serem contabilizadas no segmento seguinte durante a alteração do equalizador.

## 9. Resultados experimentais

- [Resultados experimentais do recetor final](Final-Receiver-Results)
- [Ficheiros CSV e gráficos](https://github.com/Mariapeixoto12/SDR-project/tree/main/final_version/results)