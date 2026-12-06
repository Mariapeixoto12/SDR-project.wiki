## 1. Objetivo

Para além da análise das tramas no GNU Radio, pretendemos validar a interpretação das tramas MAC descodificadas através de uma ferramenta externa, utilizando o Wireshark.

## 2. Implementação

Numa cópia do recetor final, ligámos a saída do WiFi Decode MAC a um bloco Socket PDU, permitindo encaminhar as tramas descodificadas através de UDP.

WiFi Decode MAC → Socket PDU → Wireshark

Como o WiFi Decode MAC já verifica e remove o FCS, utilizámos o encapsulamento wlan_withoutfcs.

| Parâmetro | Valor |
|---|---|
| Socket Mode | UDP Client |
| Endereço | 127.0.0.1 |
| Porta | 5556 |
| Encapsulamento | wlan_withoutfcs |

No Wireshark, configurámos o UDP Listener e iniciámos a captura antes de executar o recetor.

Esta ligação não altera as etapas de aquisição, sincronização e equalização, uma vez que apenas encaminha tramas já descodificadas.

## 3. Resultados

Realizámos o teste no canal 6, utilizando o equalizador STA, ganho automático Slow Attack e uma taxa de amostragem configurada de 20 MS/s.

| Parâmetro | Resultado |
|---|---:|
| Tempo de execução | 20,03 s |
| Tramas válidas no GNU Radio | 910 |
| Tramas recebidas no Wireshark | 910 |
| Tramas de controlo | 820 |
| Tramas de dados (Null) | 81 |
| Tramas de gestão | 9 |
| SNR médio | 24,21 dB |

Verificámos que o número de tramas recebidas no Wireshark coincidiu com o número de tramas validadas pelo GNU Radio.

A distribuição dos tipos de trama também coincidiu nos dois registos.

Numa repetição do teste, conseguimos descodificar 1032 tramas em aproximadamente 12 segundos.

![Captura no Wireshark](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/final_version/wireshark_demo_1032.jpg)

Através da hierarquia de protocolos apresentada pelo Wireshark, conseguimos confirmar o reconhecimento das tramas como pertencentes ao protocolo IEEE 802.11.

## 4. Conclusão

A correspondência entre as contagens permitiu validar o encaminhamento das tramas descodificadas para uma ferramenta externa.

No entanto, esta correspondência não representa um PDR de 100%, uma vez que o número total de tramas transmitidas pelo ar é desconhecido.

## Ficheiros

[Resultados da captura](https://github.com/Mariapeixoto12/SDR-project/blob/main/final_version/results/wireshark_ao_vivo.csv)