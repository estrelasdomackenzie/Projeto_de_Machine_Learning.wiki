## Referencial Teórico

A análise de acidentes de trabalho representa um domínio de estudo multidisciplinar, conectando áreas como segurança ocupacional, saúde pública e políticas previdenciárias.

No Brasil, o marco legal é a **Lei nº 8.213/91**, que define o acidente de trabalho como "o que ocorre pelo exercício do trabalho a serviço da empresa, provocando lesão corporal ou perturbação funcional que cause morte, perda ou redução da capacidade para o trabalho" (Brasil, 1991). Esta base legal fundamenta todo o sistema de registro e análise das **Comunicações de Acidente de Trabalho (CAT)**.

Segundo o **Anuário Estatístico de Acidentes do Trabalho (AEAT, 2022)**, o Brasil registrou aproximadamente **580 mil acidentes de trabalho em 2021**, com impacto econômico estimado em cerca de **1% do PIB nacional**. Conforme **Santana et al. (2020)**, os custos associados envolvem não apenas despesas médicas diretas e pagamentos de benefícios, mas também perdas de produtividade e impactos psicossociais de longo prazo.

O **Ministério do Trabalho e Previdência Social** utiliza a **Classificação Brasileira de Ocupações (CBO)** como ferramenta de referência para identificar padrões ocupacionais nos acidentes laborais. De acordo com **Wünsch Filho (2019)**, certas ocupações apresentam riscos específicos que podem ser correlacionados com fatores demográficos, ambientais e organizacionais.

No campo técnico do aprendizado de máquina, a análise preditiva de acidentes de trabalho se enquadra na categoria de **problemas de regressão**, como destacado por **Kotu & Deshpande (2019)**. Segundo os autores, modelos de regressão são particularmente adequados para estimar valores numéricos contínuos, como o volume de ocorrências em determinado período ou região. Para dados com características não-lineares complexas, como é o caso dos registros de acidentes de trabalho, **modelos baseados em árvores** têm mostrado desempenho superior.

Conforme **Larose & Larose (2019)**, o **Decision Tree Regressor** permite capturar relações hierárquicas nos dados, identificando condições de limiar que segmentam as observações em grupos homogêneos. Uma evolução dos modelos baseados em árvores é o **XGBoost**, que implementa o princípio de *boosting* para aumentar progressivamente a acurácia das previsões. Segundo **Chen & Guestrin (2016)**, o XGBoost se destaca pela sua capacidade de lidar com dados esparsos e heterogêneos, além de oferecer controle sobre o viés e a variância do modelo através de seus hiperparâmetros.

A importância da **engenharia de features** e da preparação adequada dos dados é destacada por **VanderPlas (2016)**, que enfatiza a necessidade de agregações temporais e espaciais para capturar padrões em dados de séries temporais como os registros de acidentes. Esta abordagem está alinhada com o que **Oliveira et al. (2023)** descrevem como "*reconstrução da série temporal em uma tabela de entradas e saídas*", técnica essencial para aplicação de modelos de regressão a dados sequenciais.

A **validação cruzada** e a **busca em grade para otimização de hiperparâmetros**, como descrito por **Müller & Guido (2016)**, são fundamentais para garantir a generalização do modelo e evitar o sobreajuste. Estas técnicas são particularmente relevantes em problemas como a previsão de acidentes, onde a variabilidade dos dados pode ser alta.

Por fim, na perspectiva de aplicação prática, **Filgueiras (2021)** argumenta que modelos preditivos de acidentes de trabalho podem subsidiar políticas públicas mais eficientes, possibilitando intervenções preventivas direcionadas a setores, ocupações ou regiões de maior risco.
