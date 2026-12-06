
Após a integração dos melhoramentos desenvolvidos ao longo do projeto, realizámos diferentes testes para validar o funcionamento do recetor final com o ADALM-Pluto.

## Validação experimental

- [Receção e análise de sinais Wi-Fi reais](Final-Receiver-WiFi-Reception)
- [Validação da seleção dinâmica do equalizador](Final-Receiver-Equalizer-Validation)
- [Visualização das tramas no Wireshark](Final-Receiver-Wireshark)
- [Avaliação da influência do ganho do Pluto](Final-Receiver-Gain-Analysis)

## Principais resultados

| Ensaio | Resultado |
|---|---|
| Receção de tráfego Wi-Fi real | 1196 tramas válidas |
| Seleção dinâmica do equalizador | Alteração sem interromper o recetor |
| Validação com Wireshark | 910 de 910 tramas encaminhadas |
| Ensaio de ganho | Melhores medianas com ganho manual de 40 dB |
| Tramas consecutivas | PDR de 5% para 100% aos 10,05 µs |

## Conclusão

Os testes realizados permitiram validar o funcionamento do recetor final, desde a aquisição das amostras até à descodificação e interpretação das tramas MAC.

Conseguimos também avaliar experimentalmente a influência dos parâmetros de sincronização, dos algoritmos de equalização e do ganho na receção.

Apesar dos overflows observados durante a aquisição, o recetor demonstrou capacidade de receber e descodificar sinais IEEE 802.11 OFDM reais.

A avaliação quantitativa do PDR foi realizada separadamente, utilizando sinais controlados.

## Ficheiros

[Resultados experimentais e gráficos](https://github.com/Mariapeixoto12/SDR-project/tree/main/final_version/results)