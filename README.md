# Projeto SPBD 2026/27 — Poupança de energia com baterias domésticas

**Unidade Curricular:** Sistemas para Processamento de Big Data  
**Instituição:** NOVA School of Science and Technology (NOVA FCT)

## Autores

- Sofia Tanganho - 77655
- Vasco Santos - 77511

## Descrição do projeto

O projeto tem como objetivo analisar os padrões de consumo de energia elétrica de 11 clientes residenciais, comparar diferentes tarifas de eletricidade e avaliar a viabilidade económica da instalação de baterias domésticas.

## Conteúdo da submissão

O arquivo de submissão contém o notebook com todo o código desenvolvido, os dados originais fornecidos no enunciado, as figuras geradas, o relatório final do projeto em formato PDF e os dois documentos referentes à utilização de ferramentas de inteligência artificial.

### Código e dados

O ficheiro `projeto.ipynb` contém a implementação do projeto em Python, recorrendo a DuckDB, Pandas, NumPy, Matplotlib e SciPy.

O notebook encontra-se organizado nas seguintes etapas:

- Exploração e análise da qualidade dos dados.
- Tratamento de leituras em falta e interpolação linear em intervalos de 15 minutos.
- Identificação dos períodos tarifários e comparação das tarifas Simples, Bi-Horária e Tri-Horária.
- Caracterização e agrupamento dos consumidores.
- Simulação e dimensionamento de baterias domésticas.
- Cálculo das poupanças anuais e dos períodos de retorno do investimento.
- Análise de sensibilidade e comparação de estratégias de gestão da bateria.

A pasta `readings.parquet` contém os dados originais fornecidos no enunciado, organizados por consumidor.

A pasta `figuras` contém os gráficos gerados durante a execução do notebook e utilizados no relatório.

### Relatório

O relatório em formato PDF apresenta a metodologia adotada, os pressupostos considerados, os resultados obtidos, a respetiva análise e discussão, as limitações do estudo e as conclusões.

### Utilização de Inteligência Artificial

A submissão inclui dois documentos relativos à utilização de assistentes de inteligência artificial durante o desenvolvimento do projeto:

- `PROMPTS_Claude.md` — registo da utilização do Claude (Anthropic), principalmente na exploração e tratamento dos dados, comparação de tarifas e agrupamento dos consumidores.
- `PROMPTS_ChatGPT.md` — registo da utilização do ChatGPT (OpenAI), principalmente na simulação e dimensionamento das baterias, análise de sensibilidade e discussão dos resultados.

Ambos os documentos apresentam os pedidos efetuados, o apoio recebido e as decisões e verificações realizadas pelo grupo.

## Execução

Para reproduzir os resultados, devem ser instaladas as bibliotecas indicadas anteriormente e executadas todas as células do notebook sequencialmente, mantendo a estrutura original das pastas.