# 📈 Monitor de Criptomoedas com Python

Este projeto foi desenvolvido como parte dos meus estudos em **Ciência da Computação na UFG**. O objetivo é consumir dados reais de mercado financeiro, processá-los utilizando as bibliotecas **Pandas** e **NumPy** e gerar relatórios de análise de investimento.

## 🚀 Tecnologias Utilizadas
* **Python 3.x**
* **Pandas**: Manipulação e análise de dados (DataFrames).
* **NumPy**: Cálculos matemáticos e simulações estatísticas.
* **Requests**: Consumo de APIs externas.
* **VS Code** com Jupyter Notebooks (.ipynb).

## 📊 Funcionalidades
- Consumo de dados em tempo real via API da CoinGecko.
- Cálculo de quantidade de moedas baseada em um investimento fixo.
- Análise de variação de preços nas últimas 24h (Status de Alta/Baixa).
- Simulação de flutuação de mercado usando `numpy.random`.
- Cálculo de métricas estatísticas (Média e Mediana de preços).
- Exportação dos resultados processados para formato CSV.

## 🔗 Fonte de Dados
Os dados deste projeto são fornecidos pela **CoinGecko API**.
- **Endpoint utilizado:** [https://api.coingecko.com/api/v3/coins/markets](https://api.coingecko.com/api/v3/coins/markets)
- **Documentação oficial:** [CoinGecko API Docs](https://www.coingecko.com/en/api/documentation)

## 📂 Estrutura do Repositório
- `projeto_cripto.ipynb`: Notebook com todo o passo a passo do código.
- `data/`: Pasta contendo o relatório gerado em CSV.

---
*Desenvolvido por [Seu Nome] - Estudante de Ciência da Computação (UFG)*