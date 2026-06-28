# 🤖 AI Stock Trading Robot with Q-Learning | Robô Trader com Inteligência Artificial usando Q-Learning

---

# 🇧🇷 Português

## 📌 Descrição do Projeto

Este projeto apresenta a implementação de um **Robô Trader** desenvolvido em **Python** utilizando **Aprendizado por Reforço (Reinforcement Learning)** por meio do algoritmo **Q-Learning**.

O objetivo é construir um agente inteligente capaz de aprender estratégias de compra e venda de ações a partir da interação com um ambiente de negociação simulado, buscando maximizar o lucro ao longo do treinamento.

O modelo utiliza uma série histórica dos preços das ações da **Apple (AAPL)** entre **2015 e 2025**, armazenada em um arquivo CSV. Durante o treinamento, o agente aprende por tentativa e erro quando comprar, vender ou manter uma posição, recebendo recompensas com base no lucro obtido.

Este projeto demonstra a aplicação prática de Inteligência Artificial no mercado financeiro utilizando uma das principais técnicas de Aprendizado por Reforço.

---

## 🎯 Plano de Negócio

Desenvolver um robô baseado em Inteligência Artificial capaz de aprender automaticamente estratégias de negociação na bolsa de valores.

Dado um saldo inicial e uma série histórica dos preços das ações, o agente deve decidir quando:

- Comprar ações;
- Vender ações;
- Manter a posição.

Ao final do treinamento, o modelo apresenta o lucro obtido após executar sua política de negociação aprendida.

---

## 🧠 Inteligência Artificial Utilizada

O projeto utiliza o algoritmo **Q-Learning**, um dos métodos mais conhecidos de **Reinforcement Learning**.

Nesse algoritmo, o agente aprende por tentativa e erro, interagindo continuamente com o ambiente.

A cada decisão tomada, o agente recebe uma recompensa baseada no lucro obtido e atualiza uma **Tabela Q (Q-Table)**, armazenando o conhecimento adquirido para melhorar decisões futuras.

A estratégia de exploração utilizada é a política **Epsilon-Greedy**, que equilibra:

- Exploração de novas ações;
- Aproveitamento do conhecimento já aprendido.

---

## ✨ Características

- Implementação de um agente inteligente utilizando Q-Learning.
- Simulação de compra, venda e manutenção de ações.
- Utilização de dados históricos da Apple (AAPL).
- Aprendizado baseado em recompensas.
- Atualização dinâmica da Tabela Q.
- Política de decisão Epsilon-Greedy.
- Cálculo do lucro obtido durante o treinamento.
- Visualização gráfica dos resultados utilizando Plotly.

---

## ⚙️ Tecnologias Utilizadas

- Python
- NumPy
- Pandas
- Plotly
- Random
- Jupyter Notebook
- Arquivo CSV contendo dados históricos da Apple (AAPL)

---

## 📂 Estrutura do Projeto

```text
robo/
│
├── robo.ipynb
├── AAPL_stock_2015_2025.csv
├── requirements.txt
└── README.md
```

---

## 📊 Base de Dados

O projeto utiliza uma base histórica contendo os preços das ações da **Apple (AAPL)** no período de **2015 a 2025**.

As principais informações utilizadas são:

- Data
- Preço de fechamento (Close)
- Preço máximo (High)
- Preço mínimo (Low)
- Preço de abertura (Open)
- Volume negociado

Para o treinamento do agente é utilizada a coluna **Close**, representando o preço de fechamento diário.

---

## 🔄 Fluxo de Execução

O funcionamento da aplicação segue as seguintes etapas:

1. Importação das bibliotecas.
2. Leitura do arquivo CSV contendo os preços históricos.
3. Tratamento dos dados.
4. Conversão da coluna **Close** para valores numéricos.
5. Criação do ambiente de negociação.
6. Definição das ações disponíveis.
7. Inicialização da Tabela Q.
8. Definição dos hiperparâmetros.
9. Treinamento utilizando Q-Learning.
10. Atualização da política do agente.
11. Cálculo do lucro final.
12. Visualização dos resultados.

---

## 📈 Estados e Ações

### Estados

Cada estado representa um momento da série histórica de preços das ações.

### Ações

O agente pode executar três ações:

| Código | Ação |
|--------:|------|
| 0 | Comprar |
| 1 | Vender |
| 2 | Manter |

---

## 💰 Sistema de Recompensas

Após cada decisão, o agente calcula o lucro obtido considerando:

- saldo disponível;
- quantidade de ações em carteira;
- preço atual da ação.

A recompensa é utilizada para atualizar a Tabela Q, permitindo que o agente aprenda estratégias mais lucrativas ao longo do treinamento.

---

## ⚙️ Hiperparâmetros

O treinamento utiliza os seguintes hiperparâmetros:

| Hiperparâmetro | Valor | Descrição |
|---------------|------:|-----------|
| Número de episódios | 1000 | Quantidade de treinamentos realizados pelo agente. |
| Alpha (α) | 0.1 | Taxa de aprendizado. |
| Gamma (γ) | 0.99 | Fator de desconto para recompensas futuras. |
| Epsilon (ε) | 0.1 | Probabilidade de exploração da política Epsilon-Greedy. |

---

## 📚 Conceitos de Inteligência Artificial Aplicados

### Estado (State)

Representa o momento atual do ambiente de negociação.

### Ação (Action)

Decisão tomada pelo agente:

- Comprar
- Vender
- Manter

### Recompensa (Reward)

Valor calculado com base no lucro obtido após cada ação.

### Política (Policy)

Estratégia utilizada pelo agente para escolher suas ações.

### Q-Table

Tabela que armazena o valor esperado de cada ação em cada estado.

### Epsilon-Greedy

Estratégia que alterna entre:

- Explorar novas ações;
- Explorar o conhecimento já aprendido.

---

## ▶️ Como Executar

Clone o repositório:

```bash
git clone https://github.com/SEU-USUARIO/robo.git
```

Entre na pasta do projeto:

```bash
cd robo
```

Crie um ambiente virtual.

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

Execute o notebook:

```bash
jupyter notebook
```

Abra o arquivo:

```
robo.ipynb
```

---

## 📈 Resultado Esperado

Após o treinamento, o agente aprende uma política capaz de tomar decisões de compra e venda buscando maximizar o lucro utilizando apenas as experiências adquiridas durante os episódios de treinamento.

---

## 🚀 Possíveis Melhorias

- Implementar Deep Q-Network (DQN).
- Incluir custos de corretagem.
- Simular múltiplos ativos financeiros.
- Utilizar indicadores técnicos (RSI, MACD, Médias Móveis).
- Aplicar otimização automática de hiperparâmetros.
- Comparar diferentes algoritmos de Reinforcement Learning.
- Implementar validação utilizando dados fora da amostra.

---

## 🎓 Aprendizados

Durante o desenvolvimento deste projeto foram aplicados conceitos relacionados a:

- Inteligência Artificial
- Reinforcement Learning
- Q-Learning
- Processamento de dados com Pandas
- Computação Numérica com NumPy
- Simulação de negociações financeiras
- Visualização de dados com Plotly

---

## 👩‍💻 Autora

**Elisandra Rodrigues**

Projeto desenvolvido para fins de estudo em **Machine Learning**, **Reinforcement Learning**, **Inteligência Artificial** e **Ciência de Dados**. Projeto baseado nas aulas da Data Science Academy (DSA).

---

# 🇺🇸 English

## 📌 Project Description

This project implements an **AI Stock Trading Robot** developed in **Python** using the **Q-Learning** Reinforcement Learning algorithm.

The objective is to build an intelligent agent capable of learning stock trading strategies by interacting with a simulated trading environment and maximizing cumulative profit.

The model uses historical **Apple (AAPL)** stock prices from **2015 to 2025** stored in a CSV file. Throughout training, the agent learns when to buy, sell, or hold stocks through trial and error.

---

## 🎯 Business Objective

Develop an Artificial Intelligence trading agent capable of automatically learning stock market strategies.

Given an initial balance and historical stock prices, the agent decides when to:

- Buy
- Sell
- Hold

After training, the learned policy is used to maximize profit.

---

## 🧠 Artificial Intelligence Technique

The project uses **Q-Learning**, one of the most popular Reinforcement Learning algorithms.

The agent continuously interacts with the environment and updates a **Q-Table**, which stores the expected value of each action for every observed state.

Decision-making follows the **Epsilon-Greedy** policy, balancing exploration and exploitation.

---

## ✨ Features

- Reinforcement Learning implementation.
- Q-Learning algorithm.
- Stock trading simulation.
- Historical Apple stock prices.
- Dynamic Q-Table updates.
- Epsilon-Greedy policy.
- Profit calculation.
- Interactive visualization using Plotly.

---

## ⚙️ Technologies

- Python
- NumPy
- Pandas
- Plotly
- Random
- Jupyter Notebook
- CSV historical dataset

---

## 📂 Project Structure

```text
robo/
│
├── robo.ipynb
├── AAPL_stock_2015_2025.csv
├── requirements.txt
└── README.md
```

---

## 📊 Dataset

The project uses historical **Apple (AAPL)** stock prices between **2015 and 2025**.

The dataset contains:

- Date
- Close
- High
- Low
- Open
- Volume

The **Close** price is used during the learning process.

---

## 🔄 Workflow

1. Import libraries.
2. Load historical data.
3. Data preprocessing.
4. Convert Close prices to numeric values.
5. Configure trading environment.
6. Define available actions.
7. Initialize the Q-Table.
8. Configure hyperparameters.
9. Train the agent.
10. Update the Q-Table.
11. Compute final profit.
12. Display results.

---

## 📈 States and Actions

### States

Each state represents a point in the historical stock price series.

### Actions

| Code | Action |
|------:|--------|
| 0 | Buy |
| 1 | Sell |
| 2 | Hold |

---

## 💰 Reward Function

The reward is calculated based on:

- Available balance
- Number of owned shares
- Current stock price

The Q-Table is updated after every interaction to improve future decisions.

---

## ⚙️ Hyperparameters

| Hyperparameter | Value |
|---------------|------:|
| Episodes | 1000 |
| Alpha | 0.1 |
| Gamma | 0.99 |
| Epsilon | 0.1 |

---

## ▶️ Running the Project

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/robo.git
```

Create and activate a virtual environment.

Install dependencies:

```bash
pip install -r requirements.txt
```

Run:

```bash
jupyter notebook
```

Open:

```
robo.ipynb
```

---

## 📈 Expected Results

After training, the agent learns an optimized trading strategy capable of making buy, sell and hold decisions that maximize cumulative profit.

---

## 🚀 Future Improvements

- Deep Q-Network (DQN)
- Transaction costs
- Multi-asset trading
- Technical indicators
- Hyperparameter optimization
- Comparison with other Reinforcement Learning algorithms

---

## 👩‍💻 Author

**Elisandra Rodrigues**

Project developed for studies in **Machine Learning**, **Reinforcement Learning**, **Artificial Intelligence**, and **Data Science**. This project is based on Data Science Academy (DSA) classes.