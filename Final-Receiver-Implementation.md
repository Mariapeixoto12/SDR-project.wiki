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

Optámos por manter o WiFi Sync Short original, uma vez que os resultados obtidos com o mecanismo adaptativo do comprimento das tramas não justificaram a sua integração na versão final.

## 2. Configuração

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
| Sync Length / Input Delay | 240 amostras |
| Equalizador inicial | STA |
| Intervalo de apresentação das estatísticas | 5 s |

A configuração de 240 amostras foi selecionada com base nos resultados obtidos no [estudo de tramas consecutivas](Consecutive-Frame-Detection).

Mantivemos o modo de ganho automático Slow Attack, tendo em conta os resultados do [estudo da influência do ganho](Final-Receiver-Gain-Analysis).

Definimos o STA como equalizador inicial, mantendo a possibilidade de selecionar LS, LMS, COMB ou STA durante a execução.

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

### Procedimento

1. Abrir `final_version/week8_final_pluto.grc`.
2. Configurar o URI e a frequência.
3. Gerar o código Python (F5).
4. Executar o circuito (F6).
5. Selecionar o equalizador pretendido.
6. Terminar normalmente a execução.

Sempre que alteramos o equalizador, as estatísticas são reiniciadas e é criado um novo ficheiro CSV.

## 5. Análise dos resultados

A partir da pasta principal do projeto, executar:

```bash
python final_version/analyze_results.py
```

Por defeito, é analisado o CSV mais recente.

Para analisar um ficheiro específico:

```bash
python final_version/analyze_results.py caminho_do_ficheiro.csv
```

O script gera gráficos relativos ao SNR, CFO, número acumulado de tramas válidas, modulações e tipos e subtipos MAC, bem como um ficheiro `summary.csv` com o resumo estatístico.

## 6. Visualização no Wireshark

A visualização das tramas MAC no Wireshark foi realizada através de uma ligação UDP temporária à saída do WiFi Decode MAC.

A configuração e os resultados deste ensaio encontram-se descritos em [Wireshark Validation](Final-Receiver-Wireshark).

## 7. Limitações

Apesar dos melhoramentos introduzidos, identificámos alguns aspetos que poderão ser melhorados:

- Redução dos overflows durante a aquisição das amostras.
- Descodificação de tramas consecutivas para intervalos temporais inferiores aos validados com sucesso.
- Associação das tramas ainda em processamento às respetivas estatísticas durante a alteração do equalizador.

## 8. Validação experimental

[Experimental Results](Final-Receiver-Results)