## 1. Validação experimental

Para validar esta funcionalidade, utilizámos o ADALM-Pluto para receber sinais Wi-Fi reais e alterámos o equalizador durante a execução do circuito.

O objetivo destes testes não foi comparar novamente o desempenho dos equalizadores, mas sim verificar se era possível:

- Alterar o equalizador sem interromper a execução do circuito.
- Continuar a receber e descodificar tramas após cada alteração.
- Reiniciar as estatísticas do recetor.
- Guardar os resultados de cada segmento de receção em ficheiros CSV separados.

## 2. Resultados obtidos

Durante os testes, alternámos entre os quatro algoritmos de equalização disponíveis.

| Funcionalidade | Resultado |
|---|---|
| Seleção dinâmica do equalizador | Validada com LS, LMS, COMB e STA |
| Execução do circuito | Mantida durante a alteração do equalizador |
| Descodificação MAC | Receção de tramas válidas após a alteração |
| Estatísticas do recetor | Reiniciadas após cada alteração |
| Exportação dos resultados | Criação de ficheiros CSV separados |

![Alteração do equalizador durante a execução](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/interactive_receiver/runtime_switch_1.png)

*Figura 1 - Estatísticas do recetor durante a alteração do equalizador.*

![Estatísticas após alteração do equalizador](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/interactive_receiver/runtime_switch_2.png)

*Figura 2 - Estatísticas obtidas após uma nova alteração do equalizador.*

Verificámos que, sempre que alteramos o equalizador, o MAC Frame Counter apresenta os resultados do segmento anterior e inicia uma nova contagem.

Desta forma, conseguimos utilizar diferentes equalizadores durante a mesma sessão de receção e guardar os respetivos resultados separadamente.

## 3. Discussão dos resultados

Os testes realizados permitiram validar a alteração do equalizador durante a execução do circuito, sem ser necessário parar e reiniciar o recetor.

A receção de tramas válidas após a alteração confirmou que a cadeia de receção continuava funcional com o novo equalizador.

Contudo, não avaliámos especificamente a existência de perdas de tramas durante a transição entre algoritmos.

Tal como nos testes anteriores com o ADALM-Pluto, não controlámos a quantidade de tráfego Wi-Fi presente no canal e observámos a ocorrência de overflows durante a aquisição das amostras.

Por este motivo, o número de tramas descodificadas em cada segmento não permite estabelecer uma comparação direta entre os equalizadores nem calcular o PDR.

Existe ainda a possibilidade de algumas tramas que se encontram em processamento no momento da alteração serem contabilizadas no segmento do novo equalizador.

Assim, os ficheiros CSV permitem analisar os diferentes segmentos de receção, mas não garantem uma associação rigorosa de todas as tramas ao equalizador que efetivamente as processou durante a transição.

Para comparar quantitativamente o desempenho dos algoritmos, consideramos mais adequados os testes independentes com gravações controladas realizados anteriormente.

- [Avaliação do desempenho dos equalizadores](Channel-Equalization-Performance)
- [PDR em função do SNR](Packet-Delivery-Ratio)

## 4. Dados experimentais

Os ficheiros CSV gerados durante os testes encontram-se disponíveis na seguinte pasta:

- [Resultados experimentais](https://github.com/Mariapeixoto12/SDR-project/tree/main/enhancements/interactive_receiver/results)

As imagens registadas durante a validação desta funcionalidade encontram-se disponíveis em:

- [Imagens dos testes experimentais](https://github.com/Mariapeixoto12/SDR-project/tree/main/prints/interactive_receiver)

## 5. Conclusão

Com este melhoramento, conseguimos alterar o algoritmo de equalização durante a receção de sinais Wi-Fi reais, sem interromper a execução do circuito.

Conseguimos também separar automaticamente as estatísticas e os ficheiros CSV sempre que selecionamos um equalizador diferente.

Apesar das limitações associadas à transição entre algoritmos, esta funcionalidade permite utilizar os quatro equalizadores num único circuito e facilita a realização de testes exploratórios.

Ao contrário do mecanismo de processamento adaptativo do comprimento das tramas, considerámos que esta funcionalidade apresenta uma vantagem prática para o recetor, tornando a sua utilização mais flexível.

Por este motivo, optámos por incluir esta funcionalidade na versão final do recetor.

---

- [Consultar a implementação](Runtime-Equalizer-Selection-Implementation)
- [Processamento adaptativo do comprimento das tramas](Adaptive-Frame-Length-Processing)
- [Implementação do recetor final](Final-Receiver-Implementation)
- [Validação da seleção dinâmica no recetor final](Final-Receiver-Equalizer-Validation)