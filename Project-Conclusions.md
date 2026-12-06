## 1. Conclusão global

Ao longo deste projeto, desenvolvemos e validámos experimentalmente um recetor OFDM IEEE 802.11 utilizando GNU Radio e ADALM-Pluto.

Partindo da implementação apresentada por Bloessl et al., desenvolvemos progressivamente as diferentes etapas da cadeia de receção, desde a deteção dos preâmbulos até à descodificação das tramas MAC.

Posteriormente, adaptámos o recetor para a receção de sinais Wi-Fi reais e investigámos diferentes possibilidades de melhoramento, avaliando experimentalmente as suas vantagens e limitações.

## 2. Síntese dos melhoramentos

| Melhoramento / Estudo | Principal resultado | Integração no recetor final |
|---|---|:---:|
| Normalização simétrica da autocorrelação | Consideração da potência das duas janelas de amostras | Sim |
| Substituição dos blocos Moving Average por filtros FIR | Eliminação dos valores indefinidos nos ensaios realizados | Sim |
| Geração controlada de tramas | Validação com um número conhecido de tramas transmitidas | Ferramenta experimental |
| Avaliação dos equalizadores | Identificação da influência das condições do canal no desempenho dos algoritmos | Estudo experimental |
| PDR em função do SNR | Caracterização do desempenho de diferentes modulações e equalizadores | Estudo experimental |
| Processamento adaptativo do comprimento das tramas | Redução das amostras encaminhadas, sem melhoria computacional demonstrada | Não |
| Descodificação de tramas consecutivas | Aumento do PDR de 5% para 100% para um intervalo de 10,05 µs | Sim |
| Seleção dinâmica do equalizador | Alteração do algoritmo sem reiniciar o circuito | Sim |
| Monitorização automática | Recolha de estatísticas, exportação para CSV e geração de gráficos | Sim |
| Influência do ganho do Pluto | Seleção do modo automático Slow Attack | Configuração final |
| Encaminhamento para Wireshark | Validação da interpretação externa das tramas MAC | Validação experimental |

## 3. Principais resultados experimentais

### Sincronização e estabilidade numérica

A substituição dos blocos Moving Average por filtros FIR permitiu eliminar os 343 valores indefinidos observados num ensaio preliminar, mantendo a normalização simétrica da autocorrelação.

Na comparação final dos recetores, obtivemos uma taxa mediana de processamento de 16,46 MS/s, superior às das versões Upgraded e Optimized, mantendo a descodificação das 6624 tramas obtidas com a versão Upgraded.

### Desempenho dos equalizadores

Os ensaios com ruído AWGN, multipath e fading demonstraram que o desempenho dos equalizadores depende das características do canal.

O STA apresentou resultados consistentes nas diferentes condições testadas, justificando a sua utilização como equalizador inicial. Mantivemos, contudo, a possibilidade de selecionar qualquer um dos quatro algoritmos durante a execução.

### Processamento adaptativo das tramas

A implementação adaptativa permitiu reduzir o número de amostras encaminhadas em 9,83% para 64-QAM e 1,46% para BPSK, mantendo a descodificação das 20 tramas nas configurações com uma margem de 400 amostras.

No entanto, a ausência de uma melhoria computacional demonstrada e a dependência da informação de tramas anteriores levaram-nos a manter o WiFi Sync Short original.

### Tramas consecutivas

A redução do Sync Length e do Delay de 320 para 240 amostras permitiu aumentar o PDR de 5% para 100% para tramas separadas por aproximadamente 10,05 µs, em condições controladas.

Não conseguimos, contudo, resolver a limitação observada para intervalos de 5,05 µs.

### Receção de sinais Wi-Fi reais

Após a integração dos parâmetros de sincronização de 240 amostras, validámos novamente o funcionamento do recetor com o ADALM-Pluto.

| Parâmetro | Resultado |
|---|---:|
| Tramas MAC válidas | 1196 |
| SNR médio | 23,11 dB |
| CFO absoluto médio | 8,61 kHz |
| Tramas RTS | 436 |
| Tramas CTS | 362 |

Validámos também o encaminhamento das tramas para o Wireshark, a seleção dinâmica do equalizador e a influência do ganho, através de ensaios realizados antes da última alteração da sincronização, com a configuração de 320 amostras.

## 4. Limitações

Apesar dos resultados obtidos, identificámos algumas limitações:

- Ocorrência de overflows durante a aquisição das amostras através do ADALM-Pluto.
- Dificuldades na descodificação de tramas com intervalos temporais muito reduzidos.
- Número limitado de tramas e realizações de canal nos ensaios controlados.
- Impossibilidade de calcular o PDR na receção de tráfego Wi-Fi real sem conhecer o número de tramas transmitidas.
- Possível associação incorreta das tramas às estatísticas durante a transição entre equalizadores.
- Ausência de repetição dos ensaios de Wireshark, seleção dinâmica do equalizador e influência do ganho após a alteração da sincronização para 240 amostras.

## 5. Considerações finais

Consideramos que os principais objetivos do projeto foram atingidos, tendo conseguido desenvolver, melhorar e validar experimentalmente um recetor IEEE 802.11 OFDM com capacidade de receção de sinais Wi-Fi reais.

A utilização de gravações controladas permitiu avaliar quantitativamente diferentes aspetos do recetor, enquanto os ensaios com o ADALM-Pluto permitiram validar o funcionamento da cadeia de receção em condições reais.

Nem todos os melhoramentos estudados foram integrados na versão final. As decisões tomadas tiveram em consideração os resultados experimentais, a fiabilidade da descodificação e a complexidade introduzida no recetor.

O projeto permitiu-nos aprofundar os conhecimentos relativos à comunicação OFDM, à sincronização, à equalização de canal, à descodificação de tramas IEEE 802.11 e à utilização de sistemas SDR.

---

- [Implementação do recetor final](Final-Receiver-Implementation)
- [Resultados experimentais do recetor final](Final-Receiver-Results)
- [Repositório do projeto](https://github.com/Mariapeixoto12/SDR-project)