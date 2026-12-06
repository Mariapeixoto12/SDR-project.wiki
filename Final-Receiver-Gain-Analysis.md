## 1. Objetivo

Pretendemos avaliar a influência do ganho do ADALM-Pluto na receção de sinais Wi-Fi reais, comparando diferentes valores de ganho manual com o modo automático Slow Attack.

## 2. Procedimento experimental

Realizámos três testes de 20 segundos para cada configuração de ganho, alternando a ordem dos ensaios e mantendo os restantes parâmetros constantes.

| Parâmetro | Valor |
|---|---|
| Frequência central | 2,437 GHz |
| Sample Rate configurado | 20 MS/s |
| Equalizador | STA |
| Sync Length / Delay | 320 amostras |
| Duração de cada teste | 20 s |
| Número de testes por configuração | 3 |
| Número total de testes | 12 |

Os ensaios foram realizados antes da redução do Sync Length e do respetivo Delay para 240 amostras.

Durante os testes, enviámos regularmente pings de 800 bytes para o mesmo router, estando também presente o restante tráfego Wi-Fi do canal.

Embora este procedimento tenha permitido gerar tráfego durante os ensaios, não controlámos a totalidade das tramas transmitidas.

## 3. Resultados

| Ganho | Mediana de tramas válidas | Mínimo–máximo | Mediana do SNR médio (dB) | Taxa mediana recebida (MS/s) |
|---|---:|---:|---:|---:|
| Manual - 20 dB | 804 | 174–2424 | 19,00 | 4,93 |
| Manual - 40 dB | 2174 | 1532–2738 | 29,65 | 4,86 |
| Manual - 60 dB | 1450 | 631–4159 | 24,75 | 4,59 |
| Slow Attack | 2134 | 1606–2788 | 26,94 | 4,58 |

![Resultados dos ensaios de ganho](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/final_version/ganho_pluto_resultados.png)

## 4. Análise dos resultados

### Influência do ganho

Com um ganho manual de 20 dB, obtivemos a menor mediana do número de tramas válidas e do SNR médio.

Ao aumentar o ganho para 40 dB, verificámos uma melhoria de ambos os indicadores.

No entanto, o aumento do ganho para 60 dB não resultou numa melhoria consistente. Um ganho excessivo pode provocar saturação ou aumentar a influência de sinais interferentes, embora não tenhamos confirmado diretamente a ocorrência destes fenómenos.

O modo Slow Attack apresentou resultados próximos dos obtidos com o ganho manual de 40 dB, com a vantagem de adaptar automaticamente o ganho às condições de receção.

A diferença entre as medianas do número de tramas válidas destas duas configurações foi de apenas 40 tramas.

Tendo em conta a variabilidade observada entre execuções e o número limitado de repetições, esta diferença não permite estabelecer uma superioridade generalizada do ganho manual de 40 dB.

### Taxa efetiva de aquisição

Verificámos também que, apesar de configurarmos uma taxa de amostragem de 20 MS/s, as taxas medianas efetivamente medidas se encontravam entre 4,58 e 4,93 MS/s.

A ocorrência de overflows em todas as configurações indica que a alteração do ganho não resolveu as limitações associadas à aquisição e ao processamento das amostras.

Assim, o número de tramas válidas depende não só das condições de receção e do ganho configurado, mas também das limitações na transferência e processamento das amostras.

### Limitações experimentais

O número de tramas transmitidas pelo ar não foi controlado, pelo que a comparação se baseia no número de tramas válidas contabilizadas durante cada execução e não no PDR.

Além disso, o SNR médio corresponde às estimativas associadas às tramas descodificadas com sucesso, não constituindo uma medição independente do SNR do canal.

## 5. Conclusão

Nas condições testadas, o ganho manual de 40 dB apresentou os melhores resultados em termos da mediana do número de tramas válidas e do SNR médio.

No entanto, tendo em conta a proximidade dos resultados obtidos com o modo Slow Attack e a possibilidade de adaptação automática às condições de receção, optámos por manter este modo como configuração inicial do recetor final.

Como não controlámos todo o tráfego transmitido e realizámos apenas três execuções por configuração, estes resultados não permitem determinar um ganho universalmente ótimo nem comparar diretamente o PDR das diferentes configurações.

O estudo da influência do ganho não foi repetido após a alteração do Sync Length e do Delay para 240 amostras, tendo sido mantido o modo Slow Attack na configuração final do recetor.

## Ficheiros

- [Resultados dos 12 ensaios](https://github.com/Mariapeixoto12/SDR-project/blob/main/final_version/results/ensaio_ganho_pluto.csv)
- [Implementação do recetor final](Final-Receiver-Implementation)