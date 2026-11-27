# Desafio prático – CNN com CIFAR-10

## Tempo de treino na CPU e na GPU

Antes de comparar as taxas de aprendizado, medi três épocas com a mesma CNN, batch de 256, Adam e taxa de `1e-3`. Na CPU, usei quatro processos para preparar os lotes. Na GPU, mantive o CIFAR-10 em VRAM e fiz os recortes, as inversões e a normalização dos lotes na própria GPU.

| Dispositivo | Primeira época | Média das épocas 2 e 3 |
| --- | ---: | ---: |
| CPU AMD Ryzen 5 5600X | 126,7 s | 52,9 s |
| GPU NVIDIA RTX 3080 | 2,2 s | 1,5 s |

Depois da primeira época, o treino com avaliação levou cerca de **35 vezes menos tempo na GPU** do que na CPU. A medição começa com os dados já carregados e exclui o download e a transferência inicial do dataset para a VRAM.

Na mesma RTX 3080, eu tinha registrado **7,4 s por época** com batch de 128 e lotes preparados na CPU. Com batch de 256 e preparação dos lotes na GPU, o tempo ficou em **cerca de 1,5 s por época** nesta medição. Esse ganho de aproximadamente **5 vezes** é da configuração como um todo, já que mudei o batch e o carregamento juntos.


## 1. Hiperparâmetros utilizados

Treinei a CNN do notebook duas vezes. Em cada rodada, comecei com um modelo novo e usei a mesma semente (42). A única mudança entre as duas rodadas foi a taxa de aprendizado.

- **Taxa de aprendizado** de `1e-3` na referência e `5e-4` no segundo treino
- **Épocas** 10 por rodada
- **Batch** de 256 imagens
- **Otimizador** Adam
- **Regularização** sem L1, L2 ou dropout
- **Aumento de dados** com recorte aleatório de 32 × 32 (padding de 4 pixels) e inversão horizontal com probabilidade de 50%, apenas no treino
- **Normalização** por canal, com as médias e os desvios padrão do CIFAR-10

## 2. Resultados obtidos

| Taxa de aprendizado | Acurácia no teste (época 1) | Acurácia no teste (época 5) | Acurácia no teste (época 10) | Loss final de treino |
| --- | ---: | ---: | ---: | ---: |
| `1e-3` | 51,26% | 72,83% | **78,02%** | 0,6557 |
| `5e-4` | 47,42% | 66,73% | **72,88%** | 0,8294 |

## 3. Observações

A taxa de `1e-3` funcionou melhor com as 10 épocas que usei. Ela terminou com **5,14 pontos percentuais** a mais no teste e uma loss de treino menor. Na quinta época, já tinha chegado a praticamente a mesma acurácia que a taxa de `5e-4` atingiu na décima.

Com `5e-4`, a acurácia ainda estava subindo no fim, mas o modelo aprendeu mais devagar nessa comparação. Como rodei uma vez por configuração, esse resultado vale para a semente e o número de épocas que usei.
