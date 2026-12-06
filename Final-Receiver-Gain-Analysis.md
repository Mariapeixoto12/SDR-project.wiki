## 1. Objetivo

Pretendemos avaliar a influência do ganho do ADALM-Pluto na receção de sinais Wi-Fi reais, comparando diferentes valores de ganho manual com o modo automático Slow Attack.

## 2. Procedimento experimental

Realizámos três testes de 20 segundos para cada configuração de ganho, alternando a ordem dos ensaios e mantendo os restantes parâmetros constantes.

| Parâmetro | Valor |
|---|---|
| Frequência central | 2,437 GHz |
| Sample Rate configurado | 20 MS/s |
| Equalizador | STA |
| Duração de cada teste | 20 s |
| Número total de testes | 12 |

Durante os testes, enviámos regularmente pings de 800 bytes para o mesmo router, estando também presente o restante tráfego Wi-Fi do canal.

## 3. Resultados

| Ganho | Mediana de tramas válidas | Mínimo–máximo | Mediana do SNR médio (dB) | Taxa mediana recebida (MS/s) |
|---|---:|---:|---:|---:|
| Manual - 20 dB | 804 | 174-2424 | 19,00 | 4,93 |
| Manual - 40 dB | 2174 | 1532-2738 | 29,65 | 4,86 |
| Manual - 60 dB | 1450 | 631-4159 | 24,75 | 4,59 |
| Slow Attack | 2134 | 1606-2788 | 26,94 | 4,58 |

![Resultados dos ensaios de ganho](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/final_version/ganho_pluto_resultados.png)

## 4. Análise dos resultados

Com um ganho manual de 20 dB, obtivemos a menor mediana do número de tramas válidas e do SNR médio.

Ao aumentar o ganho para 40 dB, verificámos uma melhoria de ambos os indicadores.

No entanto, o aumento do ganho para 60 dB não resultou numa melhoria consistente. Um ganho excessivo pode provocar saturação ou aumentar a influência de sinais interferentes, embora não tenhamos confirmado diretamente a ocorrência destes fenómenos.

O modo Slow Attack apresentou resultados próximos dos obtidos com o ganho manual de 40 dB, com a vantagem de adaptar automaticamente o ganho às condições de receção.

Verificámos também que, apesar de configurarmos uma taxa de amostragem de 20 MS/s, as taxas medianas efetivamente medidas se encontravam entre 4,58 e 4,93 MS/s.

A ocorrência de overflows em todas as configurações indica que a alteração do ganho não resolveu as limitações associadas à aquisição e ao processamento das amostras.

## 5. Conclusão

Nas condições testadas, o ganho manual de 40 dB apresentou os melhores resultados em termos da mediana do número de tramas válidas e do SNR médio.

No entanto, tendo em conta a proximidade dos resultados e a possibilidade de adaptação automática às condições de receção, optámos por manter o modo Slow Attack como configuração inicial do recetor final.

Como não controlámos todo o tráfego transmitido, estes resultados não permitem determinar um ganho universalmente ótimo nem comparar diretamente o PDR das diferentes configurações.

## Ficheiros

[Resultados dos 12 ensaios](https://github.com/Mariapeixoto12/SDR-project/blob/main/final_version/results/ensaio_ganho_pluto.csv)