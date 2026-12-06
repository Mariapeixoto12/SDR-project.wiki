##Recetor OFDM IEEE 802.11

### GNU Radio e ADALM-Pluto

Esta Wiki documenta o desenvolvimento, a implementação e a avaliação experimental de um recetor OFDM IEEE 802.11, utilizando GNU Radio e ADALM-Pluto.

## 1. Desenvolvimento do Recetor

Desenvolvimento progressivo do recetor OFDM IEEE 802.11 ao longo de oito semanas.

- [Semana 1 - Deteção de tramas e autocorrelação](Week-1-%E2%80%90-Frame-Detection)
- [Semana 2 - Sincronização do preâmbulo curto](Week-2)
- [Semana 3 - Sincronização do preâmbulo longo](Week-3)
- [Semana 4 - Desmodulação OFDM e FFT](Week-4)
- [Semana 5 - Equalização do canal](Week-5)
- [Semana 6 - Processamento do campo SIGNAL](Week-6)
- [Semana 7 - Descodificação de tramas MAC](Week-7)
- [Semana 8 - Interoperabilidade com o ADALM-Pluto](Week-8)

## 2. Melhoramentos e Estudos Experimentais

Implementação e avaliação experimental de melhoramentos ao recetor original.

- [Geração controlada de tramas e melhoria da sincronização](Controlled-Frame-Generation-and-Synchronization-Reliability)
- [Avaliação do desempenho dos equalizadores](Channel-Equalization-Performance)
- [PDR em função do SNR para quatro modulações](Packet-Delivery-Ratio)
- [Adaptação do limite de encaminhamento de amostras](Adaptive-Frame-Length-Processing)
- [Melhoria da deteção e descodificação de tramas consecutivas](Consecutive-Frame-Detection)
- [Seleção do equalizador durante a execução](Runtime-Equalizer-Selection)
- [Comparação do desempenho dos recetores](Week-8-Receiver-Comparison)

## 3. Recetor Final

- [Apresentação do recetor final](Final-Receiver)
- [Implementação e configuração](Final-Receiver-Implementation)
- [Resultados experimentais](Final-Receiver-Results)
  - [Receção de sinais Wi-Fi reais](Final-Receiver-WiFi-Reception)
  - [Validação da seleção dinâmica do equalizador](Final-Receiver-Equalizer-Validation)
  - [Validação com Wireshark](Final-Receiver-Wireshark)
  - [Avaliação da influência do ganho](Final-Receiver-Gain-Analysis)

## 4. Conclusão

- [Conclusão global do projeto](Project-Conclusions)

## Repositório do Projeto

[SDR-project](https://github.com/Mariapeixoto12/SDR-project)