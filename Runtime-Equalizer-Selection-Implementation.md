## 1. Objetivo

Neste melhoramento, procurámos tornar o recetor mais interativo, permitindo alterar o algoritmo de equalização durante a receção de sinais Wi-Fi, sem ser necessário parar e reiniciar o circuito GNU Radio.

## 2. Seleção do equalizador durante a execução

Para implementar esta funcionalidade, utilizámos um bloco QT GUI Chooser, associado à variável `eq_algorithm`.

Esta variável permite selecionar um dos quatro algoritmos de equalização disponíveis:

| Valor | Equalizador |
|---:|---|
| 0 | LS |
| 1 | LMS |
| 2 | COMB |
| 3 | STA |

Nesta implementação experimental, configurámos o LMS como equalizador inicial.

Sempre que selecionamos um equalizador diferente, é executada a função `set_eq_algorithm`, responsável por atualizar o MAC Frame Counter e alterar o algoritmo utilizado pelo WiFi Frame Equalizer através da função `set_algorithm`.

Desta forma, conseguimos alterar o equalizador sem interromper a execução do circuito, mantendo os restantes blocos de sincronização e descodificação.

## 3. Estatísticas e exportação dos resultados

Para permitir uma análise separada dos resultados obtidos com cada equalizador, alterámos também o bloco MAC Frame Counter.

Sempre que alteramos o equalizador durante a execução, o bloco realiza as seguintes operações:

1. Apresenta as estatísticas do segmento de receção anterior.
2. Fecha o ficheiro CSV correspondente ao equalizador anterior.
3. Atualiza a identificação do algoritmo selecionado.
4. Reinicia os contadores e as estatísticas.
5. Cria um novo ficheiro CSV.

Utilizámos ainda um mecanismo de sincronização através de um `RLock`, de forma a proteger o acesso às variáveis partilhadas do contador durante o processamento das tramas e a alteração do equalizador.

Este mecanismo protege as operações internas do contador, mas não garante a sincronização da alteração do algoritmo com todas as tramas que se encontram em processamento na cadeia de receção.

Cada ficheiro CSV é identificado pelo equalizador utilizado e pela data e hora da sua criação.

Por exemplo:

- `receiver_LMS_20261206_154206_005988.csv`
- `receiver_COMB_20261206_154302_016356.csv`

Assim, mesmo que voltemos a selecionar um equalizador anteriormente utilizado, é criado um novo ficheiro, sem substituir os resultados anteriores.

Os ficheiros são guardados automaticamente na pasta `results`, relativa à localização do Embedded Python Block.

## 4. Visualização da autocorrelação

Durante o desenvolvimento do recetor, utilizámos também um bloco QT GUI Time Sink para visualizar a autocorrelação normalizada e acompanhar a deteção dos preâmbulos.

![Visualização da autocorrelação normalizada](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/interactive_receiver/autocorrelation_plateau.png)

*Figura 1 - Visualização do plateau de autocorrelação durante a deteção de uma trama.*

Esta visualização pode ser desativada no GNU Radio quando não é necessária, evitando processamento adicional associado à interface gráfica.

## 5. Limitações

Apesar de conseguirmos alterar o equalizador durante a execução, existem algumas limitações associadas à separação das estatísticas.

Na implementação atual, o MAC Frame Counter é atualizado antes do WiFi Frame Equalizer.

Consequentemente, as tramas que ainda se encontram em processamento no momento da alteração podem ser contabilizadas no segmento correspondente ao novo equalizador, mesmo tendo sido processadas pelo anterior.

A alteração do equalizador sem reiniciar o circuito também não garante que não ocorram perdas de tramas durante a transição entre algoritmos.

Além disso, na receção de sinais Wi-Fi reais, não controlamos a quantidade nem as características das tramas transmitidas.

Por estes motivos, a seleção dinâmica do equalizador é particularmente útil para demonstrações e testes exploratórios, mas não substitui os ensaios controlados realizados anteriormente para comparar quantitativamente o desempenho dos equalizadores.

- [Avaliação do desempenho dos equalizadores](Channel-Equalization-Performance)
- [PDR em função do SNR](Packet-Delivery-Ratio)

## 6. Integração no recetor final

Esta funcionalidade permite utilizar os quatro algoritmos de equalização num único circuito, sem ser necessário interromper a sua execução para alterar o algoritmo.

Considerámos esta funcionalidade útil para a versão final do recetor, uma vez que aumenta a flexibilidade da sua utilização e permite guardar separadamente as estatísticas obtidas durante cada segmento de receção.

Na versão final, selecionámos o STA como equalizador inicial, tendo em consideração os resultados obtidos nos ensaios controlados de multipath, fading e ruído AWGN.

Mantivemos, contudo, a possibilidade de selecionar qualquer um dos quatro equalizadores durante a execução.

- [Recetor final](Final-Receiver)

## 7. Código-fonte e resultados

- [Circuito GNU Radio e código Python](https://github.com/Mariapeixoto12/SDR-project/tree/main/enhancements/interactive_receiver)
- [Ficheiros CSV](https://github.com/Mariapeixoto12/SDR-project/tree/main/enhancements/interactive_receiver/results)
- [Resultados experimentais](Runtime-Equalizer-Selection-Results)
- [Imagens dos testes](https://github.com/Mariapeixoto12/SDR-project/tree/main/prints/interactive_receiver)