### Base de Dados

A base de dados utilizada foi obtida do portal de **Dados Abertos do Governo Federal**:  
[https://dados.gov.br/dados/conjuntos-dados/comunicacoes-de-acidente-de-trabalho-cat-plano-de-dados-abertos-jun-2023-a-jun-2025](https://dados.gov.br/dados/conjuntos-dados/comunicacoes-de-acidente-de-trabalho-cat-plano-de-dados-abertos-jun-2023-a-jun-2025)

Os dados abrangem o período de **junho/2023 a dezembro/2024** e contêm registros de **Comunicação de Acidente de Trabalho (CAT)** com informações sobre o perfil do acidentado, características do acidente, dados do empregador e benefícios concedidos.

### Descrição dos Dados Originais

- **Volume**: ~889.165 registros distribuídos em 19 arquivos mensais  
- **Dimensionalidade**: 28 variáveis por registro

#### Principais Atributos

- **Data Acidente**: Data em que ocorreu o acidente  
- **CBO**: Classificação Brasileira de Ocupações do trabalhador  
- **CID-10**: Código da lesão (Classificação Internacional de Doenças)  
- **CNAE2.0 Empregador**: Classificação econômica da empresa  
- **Emitente CAT**: Responsável pelo registro da CAT  
- **Espécie do benefício**: Tipo de benefício previdenciário  
- **Filiação Segurado**: Tipo de vínculo do segurado  
- **Indica Óbito Acidente**: Indica se houve óbito  
- **Munic Empr**: Município do empregador  
- **Natureza da Lesão**: Tipo de lesão ocorrida  
- **Origem de Cadastramento CAT**: Canal de registro da CAT  
- **Parte Corpo Atingida**: Parte do corpo afetada  
- **Sexo**: Gênero do acidentado  
- **Tipo do Acidente**: Típico, trajeto ou doença ocupacional  
- **UF Munic. Acidente**: Estado do local do acidente  
- **UF Munic. Empregador**: Estado do empregador  
- **Data Afastamento**: Início do afastamento  
- **Data Nascimento**: Data de nascimento do trabalhador  
- **Agente Causador Acidente**: Agente responsável pelo acidente

---

### Transformações e Preparações Realizadas

#### Consolidação dos Arquivos Mensais

- Unificação dos 19 arquivos em um único DataFrame para análise integrada.

#### Tratamento de Valores Ausentes

- Identificados ~3% de valores ausentes em variáveis como `Agente Causador Acidente`  
- Conversão de `Data Nascimento` e `Data Acidente` para formato `datetime`  
- Remoção de registros com datas inválidas  
- Manutenção apenas de registros com informações críticas completas (CBO, UF, datas)

#### Limpeza e Padronização

- Padronização dos nomes das UFs, remoção de espaços/caracteres especiais  
- Eliminação de valores como `{ñ class}` e `Zerado` na variável `UF Munic. Acidente`  
- Remoção de registros com idade < 16 anos ou > 100 anos  
- Padronização dos códigos CBO

---

### Seleção e Engenharia de Atributos

#### Atributos Relevantes

- Perfil do trabalhador: idade, sexo, CBO  
- Dados do evento: data, local, agente causador  
- Exclusão de atributos administrativos sem impacto preditivo

#### Criação de Novas Variáveis

- **Idade**: Calculada a partir das datas  
- **Componentes temporais**: Mês, ano e dia da semana do acidente  
- **Indicadores de frequência** para agentes causadores  
- **Tempo até afastamento**, quando disponível

---

### Agregações para Modelagem

- **Modelo 1 (XGBoost)**: Agregado por CBO, mês e ano  
  - Estatísticas como média de idade, proporção de homens, frequência de agentes causadores  
- **Modelo 2 (Decision Tree)**: Agregado por UF, mês, ano e dia da semana

---

### Feature Engineering

- Criação de **proporções demográficas e de risco**  
- **One-hot encoding** para variáveis categóricas como UF, CID-10 (agrupado), Tipo do Acidente  
- Indicadores de **risco setorial** baseados na combinação CBO–CNAE

---

### Divisão dos Dados

- **80%** para treino, **20%** para teste  
- **Estratificação** aplicada para preservar a distribuição das classes no conjunto de teste

---

A preparação dos dados foi conduzida cuidadosamente para garantir que os modelos fossem capazes de extrair padrões significativos **sem introduzir vieses**. As transformações preservaram a integridade dos dados originais enquanto os adaptaram para as técnicas de *machine learning* aplicadas.
