# Previsão de Score de Crédito com Machine Learning

Este projeto consiste na criação de um modelo de **Machine Learning em Python** para prever o **score de crédito de clientes** de um banco.

O objetivo é analisar as informações de cada cliente e prever automaticamente se o score de crédito será:

- **Poor (Ruim)**
- **Standard (Ok)**
- **Good (Bom)**

A partir dessa análise, o banco pode tomar decisões mais seguras na concessão de crédito.

---

# Contexto do Projeto

Este projeto foi desenvolvido **durante uma aula prática de Python focada em Inteligência Artificial e Machine Learning**.

Durante o desenvolvimento, mantive no código **comentários e anotações feitas durante a aula**, com o objetivo de registrar meu **processo de aprendizagem**.

Essas anotações foram mantidas intencionalmente no código para que recrutadores possam acompanhar:

- como organizei o raciocínio do projeto
- como foi estruturado o processo de criação do modelo
- meu processo de aprendizado ao estudar Machine Learning

---

# Problema de Negócio

Um banco precisa avaliar o risco de crédito de seus clientes antes de liberar empréstimos ou financiamentos.

Com base no histórico e nas características dos clientes, é possível utilizar **modelos de Machine Learning** para prever automaticamente o score de crédito e auxiliar na tomada de decisão.

---

# Tecnologias Utilizadas

- Python  
- Pandas  
- Scikit-Learn  
- Machine Learning  
- Jupyter Notebook  

---

# Etapas do Projeto

## 1. Importação da Base de Dados

A base de dados contendo informações dos clientes foi importada utilizando **Pandas**.

Durante essa etapa foram analisados:

- estrutura da tabela
- tipos de dados
- possíveis dados faltantes

---

## 2. Preparação dos Dados

Para treinar o modelo de Machine Learning foi necessário separar os dados em:

- **X** → variáveis utilizadas para fazer a previsão  
- **Y** → variável que queremos prever (score de crédito)

A coluna **score_credito** foi utilizada como variável alvo do modelo.

Também foram removidas colunas que não contribuem para a previsão, como o **ID do cliente**.

---

## 3. Separação da Base de Treino e Teste

A base de dados foi dividida em:

- **70% para treino**
- **30% para teste**

Essa separação permite treinar o modelo e depois verificar se ele realmente aprendeu a identificar padrões nos dados.

---

## 4. Criação dos Modelos de Machine Learning

Foram testados dois modelos diferentes:

### Random Forest (Árvore de Decisão)

Modelo baseado em **árvores de decisão**, que analisa os dados e cria um conjunto de regras para classificar os clientes.

### KNN (K-Nearest Neighbors)

Modelo que classifica um cliente com base nos **clientes mais semelhantes da base de dados**.

---

## 5. Avaliação dos Modelos

Após o treinamento dos modelos, foi calculada a **acurácia** para verificar qual modelo realizou previsões mais corretas.

A comparação foi feita utilizando a métrica: accuracy_score

O modelo com melhor desempenho foi utilizado para realizar novas previsões.

---

## 6. Previsão para Novos Clientes

Após escolher o melhor modelo, ele foi utilizado para prever o score de crédito de **novos clientes**.

O modelo analisa as informações do cliente e retorna automaticamente a classificação:

- Poor
- Standard
- Good

---

O modelo com melhor desempenho foi utilizado para realizar novas previsões.

---

## 6. Previsão para Novos Clientes

Após escolher o melhor modelo, ele foi utilizado para prever o score de crédito de **novos clientes**.

O modelo analisa as informações do cliente e retorna automaticamente a classificação:

- Poor
- Standard
- Good

---


---

# Objetivo do Projeto

Este projeto foi desenvolvido com o objetivo de praticar:

- fundamentos de Machine Learning
- preparação de dados
- treinamento de modelos de classificação
- avaliação de modelos de previsão
- uso do Scikit-Learn para criação de modelos de IA

