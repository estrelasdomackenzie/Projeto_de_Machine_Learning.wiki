Nossa abordagem metodológica compreende as seguintes etapas:

### 1. Coleta e Consolidação de Dados
Utilizamos dados de **Comunicação de Acidente de Trabalho (CAT)** disponibilizados pelo **Plano de Dados Abertos do Governo Federal**, abrangendo o período de **junho/2023 a dezembro/2024**, totalizando aproximadamente **889.165 registros com 28 variáveis**.

### 2. Análise Exploratória de Dados
Investigamos a distribuição de acidentes por:

- **Classificação Brasileira de Ocupações (CBO)**
- **Região geográfica**
- **Perfil demográfico dos acidentados** (idade, sexo)
- **Fatores causadores**

### 3. Preparação dos Dados
Realizamos as seguintes etapas:

- Limpeza e tratamento de valores ausentes  
- Normalização de variáveis  
- Engenharia de *features* para criação de conjuntos adequados para modelagem  

### 4. Implementação de Modelos Preditivos
Desenvolvemos dois modelos de regressão:

- **Modelo 1: XGBoost Regressor**  
  Estima o número de acidentes por CBO com base em variáveis demográficas e fatores de risco.

- **Modelo 2: Decision Tree Regressor**  
  Prevê o volume de acidentes por região, utilizando características do ambiente de trabalho e fatores temporais.

### 5. Avaliação dos Modelos
Utilizamos as seguintes métricas para avaliar a qualidade das previsões:

- **Erro Quadrático Médio (MSE)**  
- **Erro Absoluto Médio (MAE)**  
- **Coeficiente de Determinação (R²)**  

### 6. Análise dos Resultados
Interpretamos os resultados obtidos, identificando **padrões e tendências relevantes** para a **prevenção de acidentes de trabalho**.
