# Atmos Databricks — Lakehouse Data Engineering Pipeline 🌦️

Pipeline de Engenharia de Dados desenvolvido utilizando Azure Databricks, Apache Spark e arquitetura Lakehouse para processamento distribuído, transformação e disponibilização de dados climáticos em arquitetura Medallion.

---

# 🚀 Objetivo

O projeto tem como objetivo construir uma pipeline de processamento de dados utilizando Azure Databricks e Apache Spark para ingestão, transformação e disponibilização de dados analíticos organizados na arquitetura Medallion (Bronze, Silver e Gold).

A solução foi desenvolvida utilizando Delta Lake para armazenamento transacional e processamento distribuído de grandes volumes de dados.

---

# 🛠️ Tecnologias utilizadas

- Azure Databricks
- Apache Spark
- PySpark
- Delta Lake
- Docker
- Python
- SQL
- Unity Catalog
- Medallion Architecture (Bronze, Silver e Gold)

---

# 🔄 Fluxo da Pipeline

Dados Brutos
      ↓
Bronze Layer
      ↓
Tratamento e Padronização
      ↓
Silver Layer
      ↓
Transformações Analíticas
      ↓
Gold Layer
      ↓
Dashboard Analítico

---

# 📂 Arquitetura do Projeto

## 🥉 Bronze Layer
- Ingestão dos dados brutos provenientes das fontes externas
- Persistência inicial dos arquivos em formato Delta
- Armazenamento dos dados sem transformações

## 🥈 Silver Layer
- Limpeza e tratamento dos dados
- Padronização dos schemas
- Validações e tratamento de valores nulos
- Unificação de múltiplas fontes de dados

## 🥇 Gold Layer
- Criação de tabelas analíticas
- Agregações e métricas para consumo analítico
- Dados preparados para dashboards e visualização

## ⚡ Processamento Distribuído
- Transformações utilizando Apache Spark e PySpark
- Escrita otimizada utilizando Delta Lake
- Particionamento de tabelas para melhor performance

---

# 🖼️ Arquitetura e Componentes

## Dashboard Analítico

![Dashboard](images/dashboard.png)

---

## Bronze Layer

![Bronze Layer](images/bronze.png)

---

## Silver Layer

![Silver Layer](images/silver_unificada.png)

---

## Gold Layer

![Gold Layer](images/gold.png)

---

# 🧠 Decisões Técnicas

## Delta Lake
Utilizado para garantir confiabilidade, versionamento e melhor performance nas operações de leitura e escrita dos dados.

## Medallion Architecture
Separação das camadas Bronze, Silver e Gold para melhor organização, governança e qualidade dos dados.

## Apache Spark
Responsável pelo processamento distribuído e transformação dos dados em larga escala.

## Particionamento
Utilizado para otimização de performance e melhor gerenciamento dos dados processados.

---

# ⚙️ Funcionalidades

- Ingestão automatizada de dados
- Processamento distribuído com Spark
- Transformações utilizando PySpark
- Armazenamento em formato Delta
- Estrutura organizada em camadas
- Ambiente containerizado com Docker
- Organização em arquitetura Medallion
- Particionamento de tabelas Delta
- Processamento analítico em larga escala

---

# 📊 Resultados

O projeto realiza o processamento e transformação distribuída de dados climáticos utilizando Apache Spark e Delta Lake, organizando os dados em uma arquitetura Medallion para consumo analítico.

A solução foi construída focando em escalabilidade, organização e boas práticas de Engenharia de Dados utilizando Azure Databricks.

---

# ▶️ Como executar o projeto

## Clone o repositório

```bash
git clone https://github.com/Gabriel-Franz/atmos-databricks.git
