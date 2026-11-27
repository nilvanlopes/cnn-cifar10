# Desafio prático – CNN com CIFAR-10

## Tempo de treino na CPU e na GPU

Antes de separar o conjunto de validação, medi três épocas para comparar o tempo de treino com a mesma CNN, batch de 256, Adam e taxa de `1e-3`. Na CPU, usei quatro processos para preparar os lotes. Na GPU, mantive o CIFAR-10 em VRAM e fiz os recortes, as inversões e a normalização dos lotes na própria GPU.

| Dispositivo | Primeira época | Média das épocas 2 e 3 |
| --- | ---: | ---: |
| CPU AMD Ryzen 5 5600X | 126,7 s | 52,9 s |
| GPU NVIDIA RTX 3080 | 2,2 s | 1,5 s |

Depois da primeira época, o treino com avaliação levou cerca de **35 vezes menos tempo na GPU** do que na CPU. A medição começa com os dados já carregados e exclui o download e a transferência inicial do dataset para a VRAM.

Na mesma RTX 3080, eu tinha registrado **7,4 s por época** com batch de 128 e lotes preparados na CPU. Com batch de 256 e preparação dos lotes na GPU, o tempo ficou em **cerca de 1,5 s por época** nesta medição. Esse ganho de aproximadamente **5 vezes** é da configuração como um todo, já que mudei o batch e o carregamento juntos.

## 1. Hiperparâmetros utilizados

Treinei a mesma CNN do zero para cada taxa na RTX 3080, com semente 42. Em cada rodada de 100 épocas, salvei os pesos nas épocas 10, 20 e 100. Como a taxa ficou fixa, os dois primeiros pontos mostram como o modelo estava com 10 e 20 épocas de treino.

- **Taxas de aprendizado** de `1e-3` e `5e-4`, fixas
- **Batch** de 256 imagens e **otimizador** Adam
- **Regularização** sem L1, L2 ou dropout
- **Aumento de dados** com recorte aleatório de 32 × 32 (padding de 4 pixels) e inversão horizontal com probabilidade de 50%, apenas na atualização dos pesos
- **Normalização** por canal, com médias e desvios padrão do CIFAR-10

Dividi as 50 mil imagens originais de treino em 45 mil para treino e 5 mil para validação, mantendo a proporção das classes. No fim de cada época, medi treino e validação com o mesmo modelo e sem aumento de dados. Após o treino, avaliei os pesos salvos nas 10 mil imagens oficiais de teste.

## 2. Resultados obtidos

| Taxa de aprendizado | Época | Acurácia no treino | Acurácia na validação | Acurácia no teste | Loss na validação |
| --- | ---: | ---: | ---: | ---: | ---: |
| `1e-3` | 10 | 79,76% | 77,12% | 77,07% | 0,6416 |
| `5e-4` | 10 | 73,75% | 72,60% | 72,49% | 0,7814 |
| `1e-3` | 20 | 85,68% | 80,78% | 80,76% | 0,5600 |
| `5e-4` | 20 | 81,30% | 77,88% | 78,21% | 0,6171 |
| `1e-3` | 100 | 95,34% | 84,20% | 84,04% | 0,5656 |
| `5e-4` | 100 | 95,21% | 84,66% | 84,23% | 0,5151 |

## 3. Curvas de treino e validação

Os pontos nas curvas marcam as épocas 10, 20 e 100. Os dois gráficos usam as mesmas escalas.

![Loss e acurácia de treino e validação com taxa 1e-3](relatorio/curvas-cifar10-1e-3.png)

![Loss e acurácia de treino e validação com taxa 5e-4](relatorio/curvas-cifar10-5e-4.png)

## 4. Observações

Com 10 e 20 épocas, `1e-3` chegou a uma acurácia maior na validação e no teste. Em 100 épocas, `5e-4` ficou ligeiramente à frente, com **84,66% na validação** e **84,23% no teste**. A diferença no teste foi de apenas 0,19 ponto percentual.

- Com `1e-3`, a menor loss de validação foi **0,4786 na época 41**. Na época 100, ela estava em 0,5656 e a acurácia de treino estava 11,14 pontos percentuais acima da de validação.
- Com `5e-4`, a menor loss de validação foi **0,4721 na época 88**. Na época 100, ela estava em 0,5151 e a acurácia de treino estava 10,55 pontos percentuais acima da de validação.

O começo das curvas mostra que o modelo ainda estava aprendendo nas duas taxas. Mais adiante, a loss de treino continua caindo enquanto a de validação fica acima do seu mínimo e a distância entre as acurácias aumenta. Esse é um sinal de overfitting. A acurácia pode melhorar mesmo quando a loss piora, porque a loss também penaliza erros feitos com muita confiança. Fiz uma rodada por taxa, então os números descrevem essas duas execuções.
