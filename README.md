# Análise de Dados Olist — Prazos de Entrega e Satisfação do Cliente

MVP desenvolvido para a disciplina de Análise de Dados e Boas Práticas da pós-graduação em Ciência de Dados da PUC-Rio.

**📓 [Acessar o MVP completo — Notebook Jupyter](https://github.com/pedroroquim-collab/MVP-Analise-de-Dados-Olist/blob/main/MVP_%E2%80%94_An%C3%A1lise_de_Dados_e_Boas_Pr%C3%A1ticas.ipynb)**

## Objetivo do projeto

Investigar a relação entre o cumprimento dos prazos de entrega e a satisfação dos consumidores no comércio eletrônico brasileiro, utilizando dados reais disponibilizados pela Olist.

## Hipóteses de pesquisa

- **H1:** Pedidos entregues após o prazo estimado tendem a apresentar avaliações inferiores às dos pedidos entregues dentro do prazo.
- **H2:** Entre os pedidos entregues com atraso, maiores períodos de atraso tendem a estar associados a avaliações inferiores.

## Metodologia

- Análise exploratória dos dados (EDA).
- Avaliação da qualidade e consistência dos dados.
- Tratamento de valores ausentes e duplicidades.
- Integração e pré-processamento das bases.
- Análise descritiva e visualização de dados.
- Teste de Mann-Whitney.
- Correlação de Spearman.

## Principais resultados

| Indicador | Resultado |
|---|---:|
| Avaliação média dos pedidos entregues dentro do prazo | 4,29 |
| Avaliação média dos pedidos entregues com atraso | 2,27 |
| Correlação entre duração do atraso e avaliação | -0,4021 |

Os resultados forneceram evidências estatísticas favoráveis às duas hipóteses, indicando uma associação negativa entre os atrasos nas entregas e a satisfação dos consumidores.

O estudo possui caráter exploratório e não estabelece relações de causalidade.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Google Colab
- GitHub

## Estrutura do repositório

- **Notebook (.ipynb):** desenvolvimento completo do estudo, incluindo análises, códigos, visualizações e conclusões.
- **dados/:** arquivos originais utilizados na análise e documentação da fonte e da licença do dataset.
- **README.md:** apresentação geral do projeto.

## Reprodutibilidade

O notebook foi desenvolvido no Google Colab e realiza o carregamento dos dados diretamente deste repositório, dispensando o download manual dos arquivos CSV.

## Fonte dos dados

[Brazilian E-Commerce Public Dataset by Olist — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

Licença: CC BY-NC-SA 4.0.

## Autor

**Pedro Roquim Resende Borges**

- Graduado em Administração.
- Pós-graduando em Ciência de Dados pela PUC-Rio.
- Analista Administrativo e Financeiro.

## Informações acadêmicas

- **Instituição:** PUC-Rio
- **Curso:** Pós-graduação em Ciência de Dados
- **Disciplina:** Análise de Dados e Boas Práticas
- **Data:** 18/12/2026
- **Versão:** 1.0
