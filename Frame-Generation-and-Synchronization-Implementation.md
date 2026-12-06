## 1. Objetivo

O objetivo deste melhoramento consistiu em validar o funcionamento do recetor IEEE 802.11 OFDM utilizando gravações controladas, com um número conhecido de tramas transmitidas e diferentes modulações.

Pretendemos também investigar os problemas de sincronização observados durante a descodificação das tramas.

## 2. Geração controlada de sinais

Alterámos o circuito `wifi_loopback.grc`, substituindo o Message Strobe por um Controlled Frame Generator, implementado através de um Embedded Python Block.

Este bloco permite configurar:

- Número de mensagens transmitidas.
- Comprimento do payload.
- Intervalo entre mensagens.

A gravação do sinal é realizada após o bloco Packet Padding e antes da introdução de perturbações no canal.

Nos testes realizados, utilizámos a seguinte configuração:

| Parâmetro | Valor |
|---|---|
| Número de mensagens | 20 |
| Payload | 1500 bytes |
| Frequência de amostragem | 20 MHz |
| Intervalo entre mensagens | 500 ms |

O intervalo de 500 ms corresponde ao intervalo temporal de geração das mensagens e não à separação entre tramas nas amostras gravadas.

Inicialmente, tentámos utilizar um payload de 2000 bytes, mas este comprimento foi rejeitado pela implementação do bloco MAC.

Optámos, assim, por utilizar um payload de 1500 bytes. Considerando os 24 bytes do cabeçalho MAC e os 4 bytes do FCS, obtivemos uma PSDU de 1528 bytes.

### Ficheiros associados

- [Circuito wifi_loopback.grc](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/wifi_loopback.grc)
- [Código Python](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/wifi_loopback.py)
- [Controlled Frame Generator](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/wifi_loopback_epy_block_0.py)

## 3. Modulação e duração das tramas

Para avaliar o funcionamento do recetor com tramas de diferentes durações, utilizámos duas modulações: BPSK 1/2 e 64-QAM 3/4.

O número de símbolos OFDM de dados necessários para transmitir uma trama é dado por:

$$
N_{SYM}=\left\lceil\frac{16+8 \times LENGTH+6}{N_{DBPS}}\right\rceil
$$

Em que:

- 16 corresponde aos bits do campo SERVICE.
- LENGTH corresponde ao comprimento da PSDU em bytes.
- 6 corresponde aos bits de TAIL.
- N_DBPS corresponde ao número de bits de dados por símbolo OFDM.

| Parâmetro | BPSK 1/2 | 64-QAM 3/4 |
|---|---:|---:|
| Encoding | 0 | 7 |
| Bits de dados por símbolo OFDM | 24 | 216 |
| Símbolos OFDM de dados | 511 | 57 |
| Amostras por PPDU (400 + 80 × símbolos) | 41280 | 4960 |

Para o mesmo comprimento de payload, verificámos que a transmissão em BPSK necessita de um número significativamente superior de símbolos OFDM.

Desta forma, conseguimos testar o recetor com tramas de diferentes durações, mantendo o mesmo comprimento de payload.

## 4. Melhoria da sincronização

Mantivemos os seguintes parâmetros para a deteção de tramas:

| Parâmetro | Valor |
|---|---|
| Delay | 16 amostras |
| NWin | 48 amostras |
| Threshold | 0.8 |
| Min Plateau | 16 amostras |

Mantivemos também a normalização simétrica da autocorrelação introduzida na Week 8 Optimized, utilizando a energia das duas janelas de amostras.

$$
M[n]=\frac{|P[n]|}{\sqrt{R[n]R[n-16]}+\epsilon}
$$

O valor de epsilon foi mantido em 1e-8, de forma a evitar divisões por zero.

Durante os primeiros testes, observámos que os blocos Moving Average originavam tags de sincronização adicionais, apesar de conhecermos o número de tramas presentes na gravação.

Inicialmente, alterámos o parâmetro Max Iter de 4096 para 48. Esta alteração melhorou os resultados obtidos com o equalizador LS, mas continuámos a observar deteções adicionais num teste com LMS.

Como o equalizador se encontra numa etapa posterior à sincronização, a alteração do equalizador não explica diretamente as diferenças observadas no número de tags de sincronização.

Decidimos, assim, substituir os dois blocos Moving Average por filtros FIR, configurados da seguinte forma:

| Parâmetro | Valor |
|---|---|
| Decimation | 1 |
| Taps | `[1.0] * nwin` |
| Número de coeficientes | 48 |

Esta implementação permite realizar a mesma soma sobre uma janela retangular de 48 amostras, sem recorrer à atualização recursiva da soma móvel.

![Sincronização através de filtros FIR](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/frame_size_modulation/fir_synchronization.png)

*Figura 1 - Implementação da sincronização através de filtros FIR, com os blocos Moving Average desativados.*

Os resultados observados motivaram uma análise mais detalhada da estabilidade numérica dos blocos Moving Average. Nos ensaios apresentados em [Receiver Performance Comparison](Week-8-Receiver-Comparison), identificámos erros de arredondamento acumulados nas somas de potência, que originavam valores indefinidos na normalização da autocorrelação.

A substituição por filtros FIR permitiu eliminar os valores indefinidos nos ensaios realizados, mantendo a normalização simétrica da autocorrelação.

### Ficheiros associados

- [Circuito do recetor](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/frame_size_modulation.grc)
- [Código Python](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/frame_size_modulation.py)
- [MAC Frame Counter](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/frame_size_modulation_epy_block_0.py)

## 5. Validação das gravações e padding

Para confirmar o número de candidatos a preâmbulo presentes nas gravações, desenvolvemos o programa `check_preambles.py`, que realiza uma análise independente da autocorrelação normalizada.

Desenvolvemos também o programa `add_padding.py`, que permite acrescentar amostras complexas de valor zero ao final das gravações.

O padding permite que os restantes blocos da cadeia de processamento continuem a receber amostras após o final da última trama, sem alterar os dados originais da gravação.

### Ficheiros associados

- [check_preambles.py](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/check_preambles.py)
- [add_padding.py](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/add_padding.py)

Para executar os programas, a partir da pasta principal do projeto:

```powershell
python enhancements/frame_generation_sync/check_preambles.py
```

```powershell
python enhancements/frame_generation_sync/add_padding.py
```

O ficheiro BIN a analisar e o número de amostras de padding devem ser configurados nos respetivos programas.

### Gravações utilizadas

- [64-QAM - Gravação original](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/64qam_1500bytes.bin)
- [64-QAM - Gravação com padding](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/64qam_1500bytes_padded.bin)
- [BPSK - Gravação original](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/bpsk_1500bytes.bin)
- [BPSK - Gravação com padding](https://github.com/Mariapeixoto12/SDR-project/blob/main/enhancements/frame_generation_sync/bpsk_1500bytes_padded.bin)

Antes de executar os circuitos, é necessário confirmar o caminho do ficheiro BIN no bloco File Source.

Estas gravações foram posteriormente utilizadas nos testes de desempenho dos equalizadores e de adaptação do comprimento de processamento das tramas.

## 6. Integração no recetor final

A implementação da sincronização através de filtros FIR foi mantida na versão final do recetor ADALM-Pluto.

O gerador controlado de tramas, as gravações e o circuito utilizado nestes testes foram guardados separadamente, permitindo reproduzir as experiências realizadas.

## Resultados experimentais

[Consultar os resultados experimentais](Frame-Generation-and-Synchronization-Results)