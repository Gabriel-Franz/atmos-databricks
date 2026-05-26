# Atmos Databricks 🌦️

Pipeline de Engenharia de Dados desenvolvida utilizando Databricks e arquitetura Lakehouse para ingestão, transformação e disponibilização de dados climáticos.

---

# 🚀 Objetivo

O projeto tem como objetivo construir uma pipeline ponta a ponta utilizando boas práticas de Engenharia de Dados, desde a ingestão até a camada analítica dos dados.

---

# 🛠️ Tecnologias utilizadas

- Databricks
- Apache Spark
- PySpark
- Delta Lake
- Docker
- Python
- SQL
- Medallion Architecture (Bronze, Silver e Gold)

---

# 📂 Arquitetura do Projeto

## Bronze Layer
- Ingestão dos dados brutos
- Persistência inicial dos arquivos

## Silver Layer
- Limpeza e tratamento dos dados
- Padronização e validações

## Gold Layer
- Criação de tabelas analíticas
- Dados prontos para consumo e análise

---

# ⚙️ Funcionalidades

- Ingestão automatizada de dados
- Processamento distribuído com Spark
- Transformações utilizando PySpark
- Armazenamento em formato Delta
- Estrutura organizada em camadas
- Ambiente containerizado com Docker

---

# ▶️ Como executar o projeto

## Clone o repositório

```bash
git clone https://github.com/Gabriel-Franz/atmos-databricks.git
