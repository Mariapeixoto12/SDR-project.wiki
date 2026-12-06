# Week 3 - Sincronização longa e desvio de frequência

Os osciladores do emissor e do recetor podem trabalhar a frequências ligeiramente diferentes. Esse desvio, o **CFO**, faz a fase do sinal rodar ao longo do tempo. Como o treino curto repete o mesmo padrão a cada 16 amostras, o **Sync Short** pode usar a diferença de fase entre repetições para fazer uma primeira correção.

Acrescentámos o **WiFi Sync Long** para afinar essa correção. O bloco procura as duas repetições da sequência longa, separadas por 64 amostras, e usa a diferença de fase entre elas para estimar o desvio que ainda resta. A entrada `in` serve para procurar a sequência. A entrada `in_delayed` recebe as mesmas amostras com atraso, para que o bloco ainda as tenha disponíveis quando souber onde deve começar a copiar e corrigir o sinal. [Circuito GNU Radio](https://github.com/Mariapeixoto12/SDR-project/blob/main/week3/week3_sync_long.grc) · [Implementação do Sync Long](https://github.com/bastibl/gr-ieee802-11/blob/ad0598e4a874f4b8e1f391a1e0323e80df2b34ff/lib/sync_long.cc)

![Dois ramos entre o Sync Short e o Sync Long, um direto e outro atrasado](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/week3/week3_diagrama.png)

## O que mudou quando alterámos o atraso?

Usámos as mesmas 1 800 amostras da Week 2, com `NWin = 48`, limiar 1,0 e Min Plateau 16.

| Sync Length | Delay | O que comparámos |
|---:|---:|---|
| 320 | 320 | Etiquetas e amostras de saída |
| 320 | 160 | Etiquetas e amostras de saída |
| 160 | 160 | Etiquetas |

Nos três casos lemos `wifi_start = 0.00201026` no Sync Short e `0.00268413` no Sync Long. Os valores da etiqueta são expressos em radianos por amostra. A etiqueta do Sync Long inclui a estimativa anterior e o ajuste feito pelo próprio bloco.

Os dois ficheiros que comparámos continham ambos **758 amostras complexas**. Ao alinhar as magnitudes, obtivemos uma correlação de aproximadamente **0,94** na zona comum. Ou seja, a consola mostrou as mesmas etiquetas, mas mudar o Delay alterou as amostras encaminhadas. [Registo da comparação](https://github.com/Mariapeixoto12/SDR-project/blob/main/week3/WEEK3.md)
