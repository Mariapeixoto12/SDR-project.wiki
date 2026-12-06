
## Enquadramento

Uma das limitações identificadas no artigo de Bloessl et al. está relacionada com a receção de tramas consecutivas, particularmente quando o intervalo entre estas é reduzido.

Embora a versão do bloco WiFi Sync Short que utilizamos já permita procurar novos preâmbulos durante a receção de uma trama, quisemos perceber se o nosso recetor continuava a apresentar limitações na descodificação de tramas consecutivas.

Para isso, gerámos sinais com diferentes intervalos entre tramas e avaliámos a influência dos parâmetros de sincronização no PDR.

## Desenvolvimento

- [Implementation](Consecutive-Frame-Detection-Implementation)
- [Experimental Results](Consecutive-Frame-Detection-Results)

## Ficheiros utilizados

Os circuitos, sinais gerados, scripts e resultados encontram-se na pasta [consecutive_frames](https://github.com/Mariapeixoto12/SDR-project/tree/main/enhancements/consecutive_frames).