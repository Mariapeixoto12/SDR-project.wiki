Realizámos diferentes testes ao longo do desenvolvimento do recetor final, com o objetivo de validar o seu funcionamento e avaliar o seu comportamento em condições reais de receção.

## Ensaios realizados

- [Real Wi-Fi Reception](Final-Receiver-WiFi-Reception)
- [Runtime Equalizer Validation](Final-Receiver-Equalizer-Validation)
- [Wireshark Validation](Final-Receiver-Wireshark)
- [Pluto Gain Analysis](Final-Receiver-Gain-Analysis)

## Principais resultados

| Ensaio | Resultado |
|---|---|
| Receção de sinais Wi-Fi reais | 1196 tramas MAC válidas |
| Seleção dinâmica do equalizador | Alteração sem interromper a execução |
| Validação com Wireshark | Correspondência entre as 910 tramas dos dois registos |
| Influência do ganho | Melhores medianas com ganho manual de 40 dB |
| Tramas consecutivas | Aumento do PDR de 5% para 100% aos 10,05 µs, em condições controladas |

## Configuração dos ensaios

Os ensaios foram realizados em diferentes fases do desenvolvimento do recetor final.

| Ensaio | Sync Length / Delay |
|---|---:|
| Receção de sinais Wi-Fi reais | 240 amostras |
| Seleção dinâmica do equalizador | 320 amostras |
| Validação com Wireshark | 320 amostras |
| Influência do ganho | 320 amostras |
| Estudo de tramas consecutivas | 320, 240, 200 e 160 amostras |

A configuração atualmente utilizada no recetor final corresponde a 240 amostras.

Os ensaios de seleção dinâmica do equalizador, validação com Wireshark e influência do ganho foram realizados antes desta alteração e não foram repetidos posteriormente.

Após a integração da configuração de 240 amostras, validámos novamente a receção de sinais Wi-Fi reais, tendo sido descodificadas 1196 tramas MAC válidas.

## Conclusão

Os resultados obtidos permitiram validar o funcionamento da cadeia de receção desenvolvida ao longo do projeto, desde a aquisição das amostras até à descodificação das tramas MAC.

Conseguimos também avaliar experimentalmente a influência da sincronização, da equalização e do ganho no comportamento do recetor.

Apesar dos overflows observados durante a aquisição, conseguimos receber e interpretar sinais IEEE 802.11 OFDM reais através do ADALM-Pluto.

A avaliação quantitativa do PDR foi realizada separadamente, utilizando sinais controlados, uma vez que não conhecemos o número total de tramas transmitidas durante os ensaios pelo ar.

## Ficheiros

[Resultados experimentais e gráficos](https://github.com/Mariapeixoto12/SDR-project/tree/main/final_version/results)