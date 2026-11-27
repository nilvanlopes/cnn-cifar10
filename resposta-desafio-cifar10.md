# Desafio prático – CNN com CIFAR-10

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
