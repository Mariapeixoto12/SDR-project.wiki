
# Seleção dinâmica do equalizador - Resultados experimentais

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
| Continuidade da receção | Receção de tramas válidas após a alteração |
| Estatísticas do recetor | Reiniciadas após cada alteração |
| Exportação dos resultados | Criação de ficheiros CSV separados |

![Alteração do equalizador durante a execução](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/interactive_receiver/runtime_switch_1.png)

*Figura 1 - Estatísticas do recetor durante a alteração do equalizador.*

![Estatísticas após alteração do equalizador](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/interactive_receiver/runtime_switch_2.png)

*Figura 2 - Estatísticas obtidas após uma nova alteração do equalizador.*

Verificámos que, sempre que alteramos o equalizador, o MAC Frame Counter apresenta os resultados do segmento anterior e inicia uma nova contagem.

Desta forma, conseguimos utilizar diferentes equalizadores durante a mesma sessão de receção e guardar os respetivos resultados separadamente.

## 3. Discussão dos resultados

Os testes realizados permitiram validar a alteração do equalizador durante a execução do circuito, sem ser necessário interromper a receção.

No entanto, tal como nos testes anteriores com o ADALM-Pluto, não controlámos a quantidade de tráfego Wi-Fi presente no canal e observámos a ocorrência de overflows durante a aquisição das amostras.

Por este motivo, o número de tramas descodificadas em cada segmento não permite estabelecer uma comparação direta entre os equalizadores nem calcular o PDR.

Existe ainda a possibilidade de algumas tramas que se encontram em processamento no momento da alteração serem contabilizadas no segmento do novo equalizador.

Assim, para comparar quantitativamente o desempenho dos algoritmos, consideramos mais adequados os testes independentes com gravações controladas realizados anteriormente.

- [Avaliação do desempenho dos equalizadores](https://github.com/Mariapeixoto12/SDR-project/wiki/Channel-Equalization-Performance)

## 4. Dados experimentais

Os ficheiros CSV gerados durante os testes encontram-se disponíveis na seguinte pasta:

- [Resultados experimentais](https://github.com/Mariapeixoto12/SDR-project/tree/main/enhancements/interactive_receiver/results)

As imagens registadas durante a validação desta funcionalidade encontram-se disponíveis em:

- [Imagens dos testes experimentais](https://github.com/Mariapeixoto12/SDR-project/tree/main/prints/interactive_receiver)

## 5. Conclusão

Com este melhoramento, conseguimos alterar o algoritmo de equalização durante a receção de sinais Wi-Fi reais, sem interromper a execução do circuito.

Conseguimos também separar automaticamente as estatísticas e os ficheiros CSV sempre que selecionamos um equalizador diferente.

Ao contrário do mecanismo de processamento adaptativo do comprimento das tramas, considerámos que esta funcionalidade apresenta uma vantagem prática para o recetor, tornando a sua utilização mais flexível.

Por este motivo, optámos por incluir esta funcionalidade na versão final do recetor.

---

[Consultar a implementação](https://github.com/Mariapeixoto12/SDR-project/wiki/Runtime-Equalizer-Selection-Implementation)
