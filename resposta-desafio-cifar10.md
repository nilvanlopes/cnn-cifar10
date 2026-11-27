# Desafio prático – CNN com CIFAR-10

## Tempo de treino na CPU e na GPU

Para comparar o tempo de treino, medi três épocas com a mesma CNN, batch de 256, Adam e taxa de `1e-3`. Na CPU, usei quatro processos para preparar os lotes. Na GPU, mantive o CIFAR-10 em VRAM e fiz os recortes, as inversões e a normalização dos lotes na própria GPU.

| Dispositivo | Primeira época | Média das épocas 2 e 3 |
| --- | ---: | ---: |
| CPU AMD Ryzen 5 5600X | 126,7 s | 52,9 s |
| GPU NVIDIA RTX 3080 | 2,2 s | 1,5 s |

Depois da primeira época, o treino com avaliação levou cerca de **35 vezes menos tempo na GPU** do que na CPU. A medição começa com os dados já carregados e exclui o download e a transferência inicial do dataset para a VRAM.

Na mesma RTX 3080, eu tinha registrado **7,4 s por época** com batch de 128 e lotes preparados na CPU. Com batch de 256 e preparação dos lotes na GPU, o tempo ficou em **cerca de 1,5 s por época** nesta medição. Esse ganho de aproximadamente **5 vezes** é da configuração como um todo, já que mudei o batch e o carregamento juntos.


## 1. Hiperparâmetros utilizados

Fiz quatro rodadas, cada uma com um modelo novo e a mesma semente (42). Comparei duas taxas de aprendizado em 10 e em 20 épocas.

- **Taxas de aprendizado** de `1e-3` e `5e-4`
- **Épocas** 10 e 20 para cada taxa
- **Batch** de 256 imagens
- **Otimizador** Adam
- **Regularização** sem L1, L2 ou dropout
- **Aumento de dados** com recorte aleatório de 32 × 32 (padding de 4 pixels) e inversão horizontal com probabilidade de 50%, apenas no treino
- **Normalização** por canal, com as médias e os desvios padrão do CIFAR-10

## 2. Resultados obtidos

| Taxa de aprendizado | Épocas | Acurácia no teste (época 1) | Acurácia no teste (época 5) | Acurácia no teste (época 10) | Acurácia final no teste | Loss final de treino |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `1e-3` | 10 | 51,26% | 72,83% | 78,02% | **78,02%** | 0,6557 |
| `5e-4` | 10 | 47,42% | 66,73% | 72,88% | **72,88%** | 0,8294 |
| `1e-3` | 20 | 51,64% | 71,57% | 78,65% | **82,14%** | 0,4751 |
| `5e-4` | 20 | 47,38% | 66,40% | 73,13% | **79,28%** | 0,6032 |

## 3. Observações

Com o mesmo limite de 10 épocas, a taxa de `1e-3` funcionou melhor. Ela terminou **5,14 pontos percentuais** à frente e na quinta época já tinha praticamente alcançado a acurácia que a taxa de `5e-4` atingiu na décima.

Nas rodadas de 20 épocas, as duas taxas melhoraram entre a décima e a vigésima época. Com `5e-4`, a acurácia subiu de **73,13% para 79,28%**. Com `1e-3`, foi de **78,65% para 82,14%**.

O melhor resultado foi **82,14% com `1e-3` em 20 épocas**, 2,86 pontos percentuais acima de `5e-4` com o mesmo número de épocas. A taxa de `1e-3` saiu na frente nos dois limites que testei. Fiz uma rodada por configuração, então os resultados descrevem essas execuções.
