## 1. Motivação

A implementação original do WiFi Sync Short utiliza um limite máximo fixo de encaminhamento de 43 200 amostras após a deteção de uma trama.

No caso de tramas mais curtas, este limite pode resultar no encaminhamento de amostras desnecessárias para os blocos seguintes do recetor.

O objetivo deste estudo consistiu em desenvolver e avaliar um mecanismo que permitisse adaptar o número de amostras encaminhadas ao comprimento esperado das tramas, procurando reduzir o processamento desnecessário sem comprometer a capacidade de descodificação do recetor.

## 2. Implementação

Desenvolvemos uma versão experimental do WiFi Sync Short através de um bloco Embedded Python, mantendo as principais funcionalidades da implementação original:

- Deteção do preâmbulo através da autocorrelação.
- Utilização dos parâmetros Threshold e Minimum Plateau.
- Correção do desvio de frequência (CFO).
- Deteção de tramas subsequentes.
- Proteção através de um limite máximo de amostras.

Implementámos também um bloco Frame Length Calculator, responsável por obter a informação relativa ao comprimento e à codificação da trama a partir do campo SIGNAL descodificado.

Esta informação é posteriormente enviada ao bloco de sincronização através de um mecanismo de feedback assíncrono.

## 3. Cálculo do comprimento das tramas

O número esperado de símbolos OFDM de dados é calculado através da expressão:

$$
N_{SYM}=\left\lceil\frac{16+8\times LENGTH+6}{N_{DBPS}}\right\rceil
$$

Em que:

- `LENGTH` corresponde ao comprimento da PSDU, em bytes.
- `N_DBPS` corresponde ao número de bits de dados por símbolo OFDM.
- 16 corresponde ao número de bits do campo SERVICE.
- 6 corresponde ao número de bits TAIL.

Considerando uma frequência de amostragem de 20 MHz, o número esperado de amostras do PPDU, sem considerar amostras adicionais entre tramas, é dado por:

$$
N_{SAMPLES}=400+80\times N_{SYM}
$$

As 400 amostras iniciais correspondem ao preâmbulo e ao símbolo SIGNAL.

Cada símbolo OFDM de dados ocupa 80 amostras, incluindo as 16 amostras do prefixo cíclico.

![Cálculo do comprimento de uma trama 64-QAM](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/dynamic_frame/qam_frame_length.png)

*Figura 1 - Cálculo do comprimento de uma trama 64-QAM, correspondente a 57 símbolos OFDM de dados e 4960 amostras.*

## 4. Limite adaptativo de encaminhamento

O bloco de sincronização utiliza a informação recebida através do mecanismo de feedback das tramas anteriormente processadas para estimar o limite de encaminhamento das tramas seguintes.

O limite adaptativo é calculado através da expressão:

$$
N_{adaptive}=\min(N_{max},N_{expected}+N_{margin})
$$

Em que:

- `N_max` corresponde ao limite máximo de encaminhamento.
- `N_expected` corresponde ao comprimento esperado da trama.
- `N_margin` corresponde à margem de segurança.

A margem de segurança permite considerar amostras adicionais necessárias ao funcionamento da cadeia de sincronização e descodificação, uma vez que o comprimento teórico do PPDU não corresponde necessariamente ao número de amostras que o WiFi Sync Short precisa de encaminhar.

Durante os testes, considerámos duas margens de segurança:

| Parâmetro | Valor |
|---|---:|
| Limite máximo original | 43200 amostras |
| Margem de segurança 1 | 200 amostras |
| Margem de segurança 2 | 400 amostras |

O limite máximo fixo foi mantido como mecanismo de proteção, sendo utilizado quando não existe informação válida para aplicar o processamento adaptativo.

Inicialmente, utilizámos o mecanismo de feedback apenas para monitorização, sem alterar o número de amostras encaminhadas.

Esta etapa permitiu verificar o funcionamento da comunicação entre o Frame Length Calculator e o bloco de sincronização antes de ativarmos o processamento adaptativo.

![Validação do mecanismo de feedback](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/dynamic_frame/qam_feedback.png)

*Figura 2 - Monitorização do mecanismo de feedback para uma trama 64-QAM.*

## 5. Avaliação experimental

Para avaliar o desempenho da implementação, utilizámos as gravações controladas desenvolvidas no melhoramento de geração de tramas e sincronização.

As gravações utilizadas contêm 20 tramas, cada uma com um payload de aplicação de 1500 bytes.

Considerámos duas configurações de modulação e codificação:

| Modulação | Taxa de codificação |
|---|---|
| BPSK | 1/2 |
| 64-QAM | 3/4 |

Para cada configuração, avaliámos:

- O limite fixo original de 43200 amostras.
- Limites fixos reduzidos.
- O limite adaptativo com margem de segurança de 400 amostras.
- O limite adaptativo com margem de segurança de 200 amostras.

Os principais parâmetros analisados foram o número de tramas MAC válidas, o número de amostras encaminhadas e o tempo de execução.

- [Geração controlada das gravações](Controlled-Frame-Generation-and-Synchronization-Reliability)
- [Resultados experimentais](Adaptive-Frame-Length-Results)

## 6. Limitações da implementação

A informação utilizada pelo mecanismo de feedback apenas fica disponível após o processamento e a descodificação do campo SIGNAL nos blocos seguintes do recetor.

Consequentemente, a implementação desenvolvida utiliza informação de tramas anteriormente processadas para estimar o comprimento das tramas seguintes, em vez de determinar diretamente o comprimento de cada nova trama detetada.

Esta abordagem apresenta limitações na receção de tráfego Wi-Fi real, uma vez que o comprimento, a modulação e a taxa de codificação podem variar entre tramas consecutivas.

Um limite de encaminhamento incorretamente estimado pode provocar a interrupção prematura do encaminhamento das amostras e comprometer a descodificação da trama.

Além disso, a redução do número de amostras encaminhadas não demonstra, por si só, uma redução da utilização do CPU ou do tempo de execução do recetor.

A substituição do bloco original, implementado em C++, por um Embedded Python Block introduz também diferenças na implementação que devem ser consideradas numa eventual comparação do desempenho computacional.

## 7. Decisão de integração no recetor final

Apesar dos resultados positivos obtidos em condições experimentais controladas, decidimos não integrar o mecanismo de processamento adaptativo na versão final do recetor com o ADALM-Pluto.

Embora tenhamos conseguido reduzir o número de amostras encaminhadas sem perder tramas em determinadas configurações, não considerámos que as vantagens demonstradas fossem suficientes para justificar a substituição da implementação original.

A dependência da informação de tramas anteriores pode comprometer a fiabilidade do recetor perante tráfego Wi-Fi heterogéneo, e não foi demonstrada uma melhoria efetiva do desempenho computacional.

Assim, optámos por manter o WiFi Sync Short original no recetor final, privilegiando a robustez e a fiabilidade da receção.

A implementação adaptativa foi mantida como um estudo experimental independente, permitindo avaliar uma possível otimização e identificar as suas vantagens e limitações.

## 8. Reprodução das experiências

Os circuitos GNU Radio, os respetivos códigos Python e os ficheiros CSV encontram-se disponíveis na seguinte pasta:

- [Código-fonte e dados experimentais](https://github.com/Mariapeixoto12/SDR-project/tree/main/enhancements/adaptive_frame_length)

## 9. Imagens experimentais

Todas as imagens registadas durante o desenvolvimento e a avaliação experimental, incluindo as diferentes configurações e os testes em que não foi possível descodificar todas as tramas, encontram-se disponíveis na seguinte pasta:

- [Imagens dos testes experimentais](https://github.com/Mariapeixoto12/SDR-project/tree/main/prints/dynamic_frame)

---

[Consultar os resultados experimentais](Adaptive-Frame-Length-Results)