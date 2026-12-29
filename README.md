## Origem do projeto

O Support Analytics é inspirado em uma solução que desenvolvi e utilizo
no acompanhamento diário dos indicadores da minha equipe de suporte,
na minha atuação como Coordenador de Suporte na Magazord.

Esta versão foi criada com finalidade didática e demonstrativa,
apresentando de forma simplificada os processos de análise de dados,
tratamento de informações e acompanhamento de indicadores de atendimento.

Para facilitar a compreensão da solução, foram abstraídas complexidades
do ambiente profissional, como integrações com plataformas de helpdesk,
autenticação e processos internos.

O projeto utiliza dados fictícios e foi desenvolvido de forma independente
para fins de estudo, demonstração técnica e portfólio profissional.


## Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Python 3.12 | Linguagem principal |
| Streamlit | Interface e dashboard |
| Pandas | Tratamento e análise de dados |
| NumPy | Cálculos numéricos |
| Plotly | Gráficos interativos |
| uv | Gerenciamento de dependências |
| Pytest | Testes automatizados |
| pytest-cov | Cobertura de testes |
| Ruff | Análise e formatação de código |


## Funcionalidades

O Support Analytics permite analisar indicadores operacionais de equipes
de suporte a partir da importação de arquivos CSV.

### Importação de dados

- Upload de arquivos CSV com dados de chamados.
- Validação das colunas necessárias.
- Tratamento de valores ausentes e identificadores duplicados.

### Dashboard

- Visão geral dos chamados.
- Distribuição por squad e analista.
- Tempo médio e mediano de primeira resposta.
- Tempo médio e mediano de resolução.
- Satisfação do cliente (CSAT).
- Taxa de avaliação dos chamados resolvidos.
- Evolução do volume de chamados ao longo do período.

### Filtros

- Período de abertura.
- Squad.
- Analista.
- Cliente.

### Dados de demonstração

O projeto disponibiliza uma amostra com 420 chamados fictícios,
distribuídos entre diferentes squads, analistas e clientes.

Os dados são utilizados exclusivamente para demonstração e testes.