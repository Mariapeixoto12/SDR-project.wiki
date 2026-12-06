# Week 2 - Deteção com o Sync Short

Na Week 1 encontrámos um patamar de autocorrelação. Nesta semana ligámos o **WiFi Sync Short** a um **Tag Debug** para ver quando o recetor assinalava uma trama. Quando reconhece o treino curto, o bloco coloca a etiqueta `wifi_start` na saída. [Circuito GNU Radio](https://github.com/Mariapeixoto12/SDR-project/blob/main/week2/week2_sync_short.grc)

Experimentámos dois parâmetros. O **Threshold** define o valor que a autocorrelação tem de ultrapassar. O **Min Plateau** define quanto tempo a correlação precisa de se manter acima desse limiar. Assim, um pico isolado pode ultrapassar o limiar sem provocar uma deteção.

## Até onde conseguimos subir o limiar?

Usámos sempre as mesmas 1 800 amostras da gravação do canal 36, a partir da posição 1 247 600, com `NWin = 48` e sem repetição do ficheiro.

| Threshold | Min Plateau | O que apareceu na consola |
|---:|---:|---|
| 1,00 | 2 | Uma etiqueta `wifi_start` |
| 1,01 | 2 | Nenhuma etiqueta |
| 1,00 | 16 | Uma etiqueta `wifi_start` |
| 1,00 | 17 | Nenhuma etiqueta |

![Autocorrelação normalizada perto de 1 durante o treino curto no excerto da Week 2](https://raw.githubusercontent.com/Mariapeixoto12/SDR-project/main/prints/week2/correlacao.png)

A passagem de 1,00 para 1,01 bastou para perder a deteção neste excerto. Também a perdemos ao exigir um patamar mais longo, mantendo o limiar em 1,00. A escolha depende tanto da altura como da duração do patamar observado. [Relatório e capturas da consola da Week 2](https://github.com/Mariapeixoto12/SDR-project/blob/main/week2/WEEK2.md)
