# Classificação Automatizada de Vestuário utilizando Redes Neurais Convolucionais (CNN)

**Disciplina:** Inteligência Artificial  
**Dupla:** Daniel Bohn e Guilherme Mattielo

## Descrição

Este projeto tem como objetivo explorar a aplicação de Redes Neurais Convolucionais (CNNs) na classificação automatizada de peças de vestuário, utilizando o dataset **Fashion MNIST**. O Fashion MNIST contém 70.000 imagens em escala de cinza de 28×28 pixels, divididas em 10 categorias de roupas e acessórios.

## Arquitetura

Construímos uma CNN **do zero** (sem Transfer Learning) com a seguinte estrutura:

- 3 blocos convolucionais (Conv2D + MaxPooling2D)
  - 32, 64 e 128 filtros respectivamente
  - Kernels 3×3 com ativação ReLU
- Camada Flatten
- Camada Densa oculta: 256 neurônios (ReLU) + Dropout (0.5)
- Camada de saída: 10 neurônios (Softmax)

## Setup

Este projeto foi desenvolvido para execução no **Google Colab**. Para utilizá-lo:

1. Acesse [Google Colab](https://colab.research.google.com/)
2. Faça upload do arquivo `fashion_mnist_cnn.ipynb`
3. Execute todas as células sequencialmente

### Dependências Locais (Opcional)

Caso queira executar localmente com Conda:

```bash
conda env create -f environment.yml
```

## Dataset

**Fashion MNIST** (Zalando Research) - 70.000 imagens, 10 classes:

| Classe | Descrição |
|--------|-----------|
| 0 | T-shirt/top (Camiseta) |
| 1 | Trouser (Calça) |
| 2 | Pullover (Suéter) |
| 3 | Dress (Vestido) |
| 4 | Coat (Casaco) |
| 5 | Sandal (Sandália) |
| 6 | Shirt (Camisa) |
| 7 | Sneaker (Tênis) |
| 8 | Bag (Bolsa) |
| 9 | Ankle boot (Bota) |

## Estrutura do Relatório (no Notebook)

1. **Introdução** - Contextualização do problema e objetivos
2. **Descrição do Problema** - Dataset, desafios e análise exploratória
3. **Solução Proposta** - Arquitetura da CNN, fundamentação teórica e hiperparâmetros
4. **Implementação** - Código e pré-processamento
5. **Resultados Experimentais** - Gráficos, métricas e análise
6. **Discussão dos Resultados** - Interpretação e hipóteses
7. **Conclusão** - Principais aprendizados e trabalhos futuros
8. **Bibliografia** - Referências utilizadas

## Referências

- Xiao, H., Rasul, K., & Vollgraf, R. (2017). Fashion-MNIST: a Novel Image Dataset for Benchmarking Machine Learning Algorithms.
- LeCun, Y., Bengio, Y., & Hinton, G. (2015). Deep learning. Nature.
- Chollet, F. (2018). Deep Learning with Python. Manning Publications.
