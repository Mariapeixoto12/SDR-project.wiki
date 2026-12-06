# Week 8 - Upgraded Receiver

## Objetivo

Nesta fase, adaptámos o recetor desenvolvido nas semanas anteriores para receber sinais Wi-Fi reais através do ADALM-Pluto.

O principal objetivo foi validar a interoperabilidade do recetor com sinais Wi-Fi pelo ar e facilitar a monitorização da receção através de um contador automático de tramas MAC válidas.

## Circuito

![Circuito da versão Upgraded](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/week8/upgraded/pluto_flowgraph_.png)

*Figura 1 - Circuito da versão Upgraded para receção de sinais Wi-Fi pelo ar.*

- [GNU Radio Flowgraph](https://github.com/Mariapeixoto12/SDR-project/blob/main/week8/upgraded/week8_upgrated.grc)
- [Código Python](https://github.com/Mariapeixoto12/SDR-project/blob/main/week8/upgraded/WEEK8_UPGRADED.py)
- [MAC Frame Counter](https://github.com/Mariapeixoto12/SDR-project/blob/main/week8/upgraded/WEEK8_UPGRADED_epy_block_0.py)

## Alterações introduzidas

Nesta versão, substituímos o `File Source` pelo `PlutoSDR Source` e removemos o `Throttle`, uma vez que a aquisição das amostras passou a ser controlada pelo próprio dispositivo SDR.

Ajustámos também a frequência central nos blocos PlutoSDR Source e WiFi Frame Equalizer, de acordo com o canal Wi-Fi utilizado.

Mantivemos a cadeia principal de sincronização e descodificação, acrescentando um bloco programável `MAC Frame Counter`, ligado à saída do WiFi Decode MAC.

Este bloco permite contabilizar automaticamente as tramas que passaram na verificação do CRC.

## Configuração experimental

Para os ensaios, ligámos o computador a uma rede Wi-Fi e identificámos os seus parâmetros através do comando:

```powershell
netsh wlan show interfaces
```

![Configuração da rede Wi-Fi](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/week8/upgraded/hotspot_configuration.png)

*Figura 2 - Identificação dos parâmetros da rede Wi-Fi utilizada nos ensaios.*

A rede utilizada operava no canal 6 da banda de 2,4 GHz, correspondente a uma frequência central de 2437 MHz.

Os principais parâmetros utilizados foram:

| Parâmetro | Valor |
|---|---|
| Fonte | ADALM-Pluto |
| Frequência central | 2437 MHz |
| Canal Wi-Fi | 6 |
| Sample Rate configurado | 20 MS/s |
| RF Bandwidth | 20 MHz |
| Buffer Size | 32768 |
| NWin | 48 amostras |
| Threshold | 0,8 |
| Min Plateau | 16 amostras |
| Sync Length | 320 amostras |
| Input Delay do Sync Long | 320 amostras |
| Equalizador | LS |

## Validação experimental

Durante os testes, conseguimos receber e descodificar tramas Wi-Fi reais através do ADALM-Pluto.

![MAC Frame Counter](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/week8/upgraded/mac_counter.png)

*Figura 3 - Contagem automática de tramas MAC válidas durante a execução.*

A utilização do MAC Frame Counter facilitou a monitorização da receção, uma vez que deixou de ser necessário acompanhar individualmente as mensagens apresentadas pelo Message Debug.

## Exemplo de trama descodificada

Através do Message Debug, conseguimos identificar uma trama do tipo **Control** e subtipo **Block ACK**.

![Block ACK](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/week8/upgraded/block_ack.png)

*Figura 4 - Exemplo de trama Block ACK descodificada.*

As tramas Block ACK são utilizadas no IEEE 802.11 para confirmar a receção de um conjunto de tramas, reduzindo a necessidade de confirmações individuais.

A identificação deste subtipo permitiu validar não só a descodificação da trama, mas também a interpretação da informação presente no cabeçalho MAC.

## Observações

Durante a execução, observámos a ocorrência de overflows, indicando que o sistema não conseguia processar continuamente todas as amostras adquiridas.

Verificámos também que a utilização simultânea do Message Debug e dos blocos de visualização aumentava a carga de processamento.

Além disso, nesta versão, o MAC Frame Counter apenas contabilizava tramas válidas, não apresentando ainda estatísticas detalhadas relativas ao SNR, CFO ou distribuição das modulações.

Como não controlámos o número total de tramas transmitidas, não foi possível calcular o PDR.

## Conclusão

Conseguimos validar a receção e descodificação de sinais Wi-Fi reais através do ADALM-Pluto, bem como automatizar a contagem das tramas MAC válidas.

As limitações observadas durante a execução motivaram o desenvolvimento da versão seguinte, na qual procurámos reduzir a carga de processamento, melhorar a monitorização da receção e automatizar a análise dos resultados.

[Week 8 - Optimized Receiver](https://github.com/Mariapeixoto12/SDR-project/wiki/Week-8-Optimized-Receiver)

## Referências

- [An IEEE 802.11a/g/p OFDM Receiver for GNU Radio - Bloessl et al.](https://doi.org/10.1145/2491246.2491248)
- [gr-ieee802-11](https://github.com/bastibl/gr-ieee802-11)

## Utilização de IA

O ChatGPT foi utilizado como apoio na organização da documentação e na resolução de problemas durante o desenvolvimento.