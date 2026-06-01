# Classificação com KNN — Dataset Breast Cancer

Notebook didático que implementa, passo a passo, um classificador **K-Nearest Neighbors (KNN)** para prever se um tumor de mama é **maligno** ou **benigno**, usando o dataset `breast_cancer` do scikit-learn.

> **Disciplina:** Machine Learning · **Algoritmo:** K-Nearest Neighbors (KNN)

## Sobre o projeto

O dataset `load_breast_cancer` (scikit-learn) traz **569 amostras** com **30 features numéricas** extraídas de imagens digitalizadas de aspiração por agulha fina (FNA) de massas mamárias. O objetivo é classificar cada amostra entre **maligno (0)** e **benigno (1)**.

O notebook cobre o fluxo completo de um projeto de classificação:

1. **Importação das bibliotecas**
2. **Carregamento e informações gerais** do dataset (shape, features, classes)
3. **Análise Exploratória (EDA)** — distribuição das classes e heatmap de correlação
4. **Pré-processamento** — divisão treino/teste estratificada (80/20) e padronização com `StandardScaler`
5. **Treinamento e seleção do melhor K** — testa K de 1 a 20 e escolhe o de maior acurácia
6. **Avaliação final** — `classification_report` com precision, recall e f1-score

## Pré-requisitos

- **Python 3.10+** (o notebook foi desenvolvido em Python 3.14)
- `pip` para instalar as dependências

As bibliotecas usadas são: `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn` e `jupyter`.

## Como rodar

### 1. Clone o repositório

```bash
git clone https://github.com/cksalmeida/knn-breast-cancer.git
cd knn-breast-cancer
```

### 2. (Recomendado) Crie um ambiente virtual

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Instale as dependências

```bash
pip install -r requirements.txt
```

### 4. Abra o notebook

```bash
jupyter notebook knn_breast_cancer.ipynb
```

Ou, se preferir o Jupyter Lab:

```bash
jupyter lab
```

Você também pode abrir o arquivo `knn_breast_cancer.ipynb` diretamente no **VS Code** (com a extensão Jupyter) ou no **Google Colab**.

### 5. Execute as células

No menu do Jupyter, use **Run → Run All Cells** (ou execute célula a célula com `Shift + Enter`) para reproduzir toda a análise, os gráficos e os resultados do modelo.

> O dataset é carregado automaticamente pelo scikit-learn — **não é necessário baixar nenhum arquivo de dados**.

## Estrutura do repositório

```
knn-breast-cancer/
├── knn_breast_cancer.ipynb   # Notebook principal com toda a análise
├── requirements.txt          # Dependências do projeto
└── README.md                 # Este arquivo
```

## Resultados

O notebook identifica automaticamente o melhor valor de **K** (entre 1 e 20) com base na acurácia no conjunto de teste e apresenta a avaliação final do modelo, atingindo alta acurácia na classificação entre tumores malignos e benignos.
