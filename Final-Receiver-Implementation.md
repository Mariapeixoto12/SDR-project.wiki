## 1. Arquitetura do recetor

A arquitetura final é constituída pelas seguintes etapas:

ADALM-Pluto Source → Sync Short → Sync Long → FFT → Frame Equalizer → MAC Decoder → MAC Frame Counter

Relativamente à implementação inicial, introduzimos os seguintes melhoramentos:

- Normalização simétrica da autocorrelação.
- Utilização de filtros FIR para o cálculo das somas da autocorrelação e da potência.
- Redução do Sync Length e do Delay de 320 para 240 amostras.
- Seleção dinâmica do algoritmo de equalização.
- Monitorização e exportação automática das estatísticas de receção.
- Desativação de visualizações desnecessárias para reduzir a carga de processamento.

Mantivemos a visualização da autocorrelação normalizada, permitindo acompanhar a deteção dos preâmbulos durante a execução.

Optámos por manter o WiFi Sync Short original, uma vez que os resultados obtidos com o mecanismo adaptativo do comprimento das tramas não justificaram a sua integração na versão final.

## 2. Configuração

| Parâmetro | Valor |
|---|---|
| Sample Rate configurado | 20 MS/s |
| Frequência central | 2,437 GHz (canal 6) |
| RF Bandwidth configurada | 20 MHz |
| Filter Mode | Auto |
| Pluto Buffer Size | 262144 |
| Gain Mode | Slow Attack |
| NWin | 48 amostras |
| Atraso da autocorrelação | 16 amostras |
| Threshold | 0,8 |
| Minimum Plateau | 16 amostras |
| Sync Length / Input Delay | 240 amostras |
| Equalizador inicial | STA |
| Intervalo de apresentação das estatísticas | 5 s |

A configuração de 240 amostras foi selecionada com base nos resultados obtidos no [estudo de tramas consecutivas](Consecutive-Frame-Detection).

Mantivemos o modo de ganho automático Slow Attack, tendo em conta os resultados do [estudo da influência do ganho](Final-Receiver-Gain-Analysis).

Definimos o STA como equalizador inicial, considerando os resultados obtidos nos ensaios de multipath, fading e ruído AWGN, mantendo a possibilidade de selecionar LS, LMS, COMB ou STA durante a execução.

A taxa de amostragem configurada no ADALM-Pluto não corresponde necessariamente à taxa efetiva de aquisição, uma vez que esta depende também da capacidade de transferência e processamento das amostras.

## 3. Ficheiros

| Ficheiro | Descrição |
|---|---|
| `week8_final_pluto.grc` | Circuito final GNU Radio |
| `week8_final_pluto.py` | Código Python gerado |
| `week8_final_pluto_epy_block_0.py` | MAC Frame Counter |
| `analyze_results.py` | Análise dos resultados e geração dos gráficos |
| `results/` | CSV e gráficos experimentais |

[Código-fonte](https://github.com/Mariapeixoto12/SDR-project/tree/main/final_version)

## 4. Execução

### Requisitos

- GNU Radio com QT GUI.
- Módulo gr-ieee802-11.
- Suporte IIO para ADALM-Pluto.
- ADALM-Pluto e antena de receção.
- Python com pandas e matplotlib.

### Identificação do ADALM-Pluto

Executar no Radioconda Prompt:

```bash
iio_info -s
```

O URI USB obtido deve ser colocado no campo IIO context URI do bloco PlutoSDR Source.

Este endereço depende do dispositivo e da ligação USB utilizada, pelo que deve ser confirmado antes da execução.

### Identificação do canal Wi-Fi

```powershell
netsh wlan show interfaces
```

| Canal | Frequência (Hz) |
|---|---:|
| 1 | 2412000000 |
| 6 | 2437000000 |
| 11 | 2462000000 |

A frequência deve ser configurada nos blocos PlutoSDR Source e WiFi Frame Equalizer, de acordo com o canal Wi-Fi que pretendemos monitorizar.

A tabela completa das frequências encontra-se disponível no [README do projeto](https://github.com/Mariapeixoto12/SDR-project).

### Procedimento

1. Abrir `final_version/week8_final_pluto.grc`.
2. Configurar o URI e a frequência central.
3. Gerar o código Python (F5).
4. Executar o circuito (F6).
5. Selecionar o equalizador pretendido.
6. Terminar normalmente a execução.

Sempre que alteramos o equalizador, são apresentadas as estatísticas do segmento anterior, os contadores são reiniciados e é criado um novo ficheiro CSV.

Os resultados são guardados automaticamente na pasta `final_version/results/`.

## 5. Análise dos resultados

A partir da pasta principal do projeto, executar:

```bash
python final_version/analyze_results.py
```

Por defeito, é analisado o ficheiro CSV mais recentemente modificado.

Para analisar um ficheiro específico:

```bash
python final_version/analyze_results.py caminho_do_ficheiro.csv
```

O programa gera automaticamente os seguintes gráficos:

- Evolução do SNR.
- Evolução do CFO.
- Evolução do CFO absoluto.
- Número acumulado de tramas válidas.
- Distribuição das modulações.
- Distribuição dos tipos MAC.
- Distribuição dos subtipos MAC.
- Distribuição do SNR por modulação.

É também gerado um ficheiro `summary.csv` com o resumo estatístico dos resultados.

Os gráficos e o resumo são guardados numa pasta associada ao ficheiro CSV analisado, dentro de `final_version/results/plots/`.

## 6. Visualização no Wireshark

A visualização das tramas MAC no Wireshark foi realizada através de uma ligação UDP temporária à saída do WiFi Decode MAC.

Este ensaio foi realizado antes da redução do Sync Length e do respetivo Delay de 320 para 240 amostras.

O objetivo consistiu em validar o encaminhamento e a interpretação das tramas MAC descodificadas através do Wireshark.

Embora a receção de sinais Wi-Fi reais tenha sido posteriormente validada com a configuração de 240 amostras, o ensaio específico com o Wireshark não foi repetido após esta alteração.

A configuração e os resultados encontram-se descritos em [Wireshark Validation](Final-Receiver-Wireshark).

## 7. Limitações

Apesar dos melhoramentos introduzidos, identificámos algumas limitações:

- Ocorrência de overflows durante a aquisição das amostras, impedindo o processamento contínuo de todas as amostras à taxa configurada.
- Dificuldades na descodificação de tramas consecutivas para intervalos temporais inferiores aos validados com sucesso.
- Possibilidade de associação incorreta das tramas ainda em processamento às respetivas estatísticas durante a alteração do equalizador.
- Impossibilidade de calcular o PDR na receção de tráfego Wi-Fi real, uma vez que não conhecemos o número total de tramas transmitidas.
- Ausência de uma validação específica com o Wireshark após a redução do Sync Length e do Delay para 240 amostras.

Os resultados obtidos em condições controladas permitem avaliar individualmente determinados aspetos do recetor, enquanto os ensaios com o ADALM-Pluto permitem validar o seu funcionamento na receção de sinais reais.

## 8. Validação experimental

- [Experimental Results](Final-Receiver-Results)
- [Real Wi-Fi Reception](Final-Receiver-WiFi-Reception)
- [Runtime Equalizer Validation](Final-Receiver-Equalizer-Validation)
- [Wireshark Validation](Final-Receiver-Wireshark)
- [Pluto Gain Analysis](Final-Receiver-Gain-Analysis)