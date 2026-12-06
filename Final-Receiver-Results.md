## Configuração dos ensaios

Os ensaios foram realizados em diferentes fases do desenvolvimento do recetor final.

| Ensaio | Sync Length / Delay |
|---|---:|
| Receção de sinais Wi-Fi reais | 240 amostras |
| Seleção dinâmica do equalizador | 320 amostras |
| Validação com Wireshark | 320 amostras |
| Influência do ganho | 320 amostras |
| Estudo de tramas consecutivas | 320 e 240 amostras, entre outros valores testados |

A configuração atualmente utilizada no recetor final corresponde a 240 amostras.

Os ensaios de seleção dinâmica do equalizador, validação com Wireshark e influência do ganho foram realizados antes desta alteração e não foram repetidos posteriormente.

Após a integração da configuração de 240 amostras, validámos novamente a receção de sinais Wi-Fi reais, tendo sido descodificadas 1196 tramas MAC válidas.