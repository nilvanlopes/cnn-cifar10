# CNN com CIFAR-10

## Preparar o ambiente

Instale o [uv](https://docs.astral.sh/uv/getting-started/installation/) e as extensões **Python** e **Jupyter** da Microsoft no VS Code.

Ao copiar o projeto para outra máquina, mantenha estes arquivos na mesma pasta:

- `cnn_cifar10_intro.ipynb`
- `pyproject.toml`
- `uv.lock`
- `.python-version`

Abra o terminal nessa pasta e escolha um comando.

**CPU**

```powershell
uv sync
```

**GPU NVIDIA com driver compatível com CUDA 13.2**

```powershell
uv sync --no-group cpu --extra cuda
```

O `uv` cria a pasta `.venv` com o Python 3.12 e as dependências do notebook. Ao atualizar o ambiente da máquina com GPU, use novamente o comando com `--extra cuda` e `--no-group cpu`.

## Executar no VS Code

1. Abra a pasta do projeto e o arquivo `cnn_cifar10_intro.ipynb`.
2. No canto superior direito, clique em **Select Kernel → Python Environments** e selecione a `.venv`.
3. Execute as células em ordem. Na etapa 1, `device(type='cuda')` indica que o PyTorch reconheceu a GPU NVIDIA. A etapa 2 baixa o CIFAR-10 para `data/` na primeira execução e reutiliza os dados depois. O treino começa na etapa 5.

## Executar no Google Colab

1. Abra ou envie o arquivo `cnn_cifar10_intro.ipynb` no Colab.
2. Clique na seta ao lado de **RAM / Disco**, no canto superior direito, e selecione **Alterar o tipo de ambiente de execução**.
3. Em **Acelerador de hardware**, escolha uma GPU disponível, como **T4**, e salve.
4. Conecte o ambiente e execute as células desde o começo. Na etapa 1, confira se aparece `device(type='cuda')`.

O ambiente hospedado pelo Colab já fornece o Python. Os comandos `uv sync` acima são para a execução local.
