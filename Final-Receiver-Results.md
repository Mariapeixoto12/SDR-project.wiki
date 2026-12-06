
Após a integração dos melhoramentos, realizámos diferentes testes para validar o funcionamento do recetor final e avaliar o seu comportamento em condições reais de receção.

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

## Conclusão

Os resultados obtidos permitiram validar o funcionamento da cadeia de receção desenvolvida ao longo do projeto, desde a aquisição das amostras até à descodificação das tramas MAC.

Conseguimos também avaliar experimentalmente a influência da sincronização, da equalização e do ganho no comportamento do recetor.

Apesar dos overflows observados durante a aquisição, conseguimos receber e interpretar sinais IEEE 802.11 OFDM reais através do ADALM-Pluto.

A avaliação quantitativa do PDR foi realizada separadamente, utilizando sinais controlados, uma vez que não conhecemos o número total de tramas transmitidas durante os ensaios pelo ar.

## Ficheiros

[Resultados experimentais e gráficos](https://github.com/Mariapeixoto12/SDR-project/tree/main/final_version/results)