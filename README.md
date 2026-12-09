# Análise e Previsão de Valor de Revenda de Veículos Elétricos

Projeto completo de Ciência de Dados desenvolvido para o **Checkpoint Cientista de Dados — Nível 2**, analisando o conjunto [`electric_vehicle_analytics.csv`](electric_vehicle_analytics.csv) (3.000 veículos elétricos, 2015–2024).

- **Fonte original dos dados:** [Kaggle — Electric Vehicle Analytics Dataset](https://www.kaggle.com/datasets/khushikyad001/electric-vehicle-analytics-dataset)
- **Notebook principal:** [`Checkpoint_Cientista_de_Dados_EVs_v2.ipynb`](Checkpoint_Cientista_de_Dados_EVs_v2.ipynb)

## Estrutura do Repositório

```text
.
├── Checkpoint_Cientista_de_Dados_EVs_v2.ipynb  # Notebook principal executado (Partes 1, 2 e 3)
├── electric_vehicle_analytics.csv              # Base de dados (3.000 registros x 25 colunas)
├── requirements.txt                            # Dependências Python
├── README.md                                   # Documentação e autoavaliação
└── .gitignore                                  # Exclusão de ambiente virtual e arquivos temporários
```

## Como Executar

### Localmente (Jupyter / VS Code)

Requer **Python 3.12+** e os pacotes listados em [`requirements.txt`](requirements.txt):

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook Checkpoint_Cientista_de_Dados_EVs_v2.ipynb
```

### Google Colab

1. Faça upload de `Checkpoint_Cientista_de_Dados_EVs_v2.ipynb` e `electric_vehicle_analytics.csv` no ambiente do Colab (na mesma pasta `/content/`).
2. Execute todas as células sequencialmente (`Ambiente de execução > Executar tudo`).

## Principais Resultados

### 1. Exploração Estatística e Comparação de Grupos
- Base íntegra: **3.000 registros**, **25 colunas**, **0 nulos** e **0 duplicados**.
- `Battery_Capacity_kWh` ($r = 0{,}916$) e `Range_km` ($r = 0{,}861$) lideram a correlação com `Resale_Value_USD`.
- `Region` apresenta diferença significativa no valor de revenda (ANOVA $F = 2{,}935, p = 0{,}032$; Kruskal-Wallis $H = 9{,}623, p = 0{,}022$), enquanto `Vehicle_Type`, `Usage_Type` e `Make` não mostram diferença estatística isolada ($p > 0{,}05$).
- Veículos a partir de 2020 possuem valor médio de revenda significativamente maior que modelos anteriores a 2020 ($p < 10^{-30}$).

### 2. Tendências de Mercado (2015–2024 e Projeção 2025–2027)
- O valor médio de revenda cresceu de **US$ 19.978 (2015)** para **US$ 24.506 (2024)** (+US$ 482,92/ano, $R^2 = 0{,}965$, $p < 0{,}001$).
- Projeção linear (OLS) para `Resale_Value_USD`: **US$ 24.913 (2025)**, **US$ 25.396 (2026)** e **US$ 25.879 (2027)**.
- Bateria média (~75 kWh), economia média de CO₂ (~15 t) e custos de manutenção/seguro mantêm patamar estável entre as safras.

### 3. Modelagem Preditiva (`Resale_Value_USD`)
| Modelo | Tipo | CV $R^2$ | Test $R^2$ | Test RMSE (USD) | Test MAE (USD) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Lasso** | Individual | 0,8990 | **0,9006** | **1.745,05** | 1.516,21 |
| **StackingEnsemble** | Ensemble | 0,8983 | 0,9000 | 1.751,00 | 1.519,19 |
| **VotingEnsemble** | Ensemble | 0,8976 | 0,8998 | 1.752,09 | **1.515,00** |
| **Ridge** | Individual | 0,8982 | 0,8990 | 1.759,02 | 1.529,30 |
| **GradientBoosting** | Individual | 0,8932 | 0,8971 | 1.775,74 | 1.527,41 |
| **RandomForest** | Individual | 0,8881 | 0,8934 | 1.807,62 | 1.531,19 |
| **HistGradientBoosting** | Individual | 0,8866 | 0,8907 | 1.830,35 | 1.565,50 |

- **Importância por permutação:** `Battery_Capacity_kWh` (`1,6752`) e `Year` (`0,1243`) concentram o poder preditivo.

## Autoavaliação (Pontos de Revisão)

- **Pontos Gerais:** `README.md` completo, dataset incluído e referenciado, notebook executado via `nbconvert` com 0 erros; repositório Git inicializado localmente pronto para `git push` no GitHub (`cleberfmodesto`).
- **Entrega #1:** Dimensão, tipos, nulos, distribuições numéricas/categóricas, testes ANOVA/Kruskal-Wallis/Tukey HSD/Welch $t$/Mann-Whitney/Pearson e gráficos explicativos concluídos.
- **Entrega #2:** Agregações anuais, gráficos de evolução, projeção OLS 2025–2027 e seção específica **Tendências de Mercado** concluídos.
- **Entrega #3:** Pré-processamento (`StandardScaler` + `OneHotEncoder`), comparação de 6 algoritmos + 2 ensembles (`VotingRegressor`, `StackingRegressor`), importância por permutação, análise de resíduos e seção **Recomendações para o Negócio** concluídos.
