# 📊 Desafio Técnico – Arquitetura Lakehouse (Bronze, Silver, Gold)

## 📌 Visão Geral

Este projeto implementa um **pipeline de dados ponta a ponta** utilizando a arquitetura **Lakehouse (Medallion)**, com o objetivo de ingerir dados brutos, realizar curadoria e disponibilizar informações analíticas prontas para extração de insights.

A solução cobre todo o ciclo de vida do dado — desde a ingestão de múltiplas fontes até a geração de indicadores e visualizações — seguindo boas práticas de **engenharia de dados**, **governança** e **análise exploratória**.

---

## 🎯 Objetivos do Projeto

- Implementar **pipelines de ingestão de dados** a partir de múltiplos formatos  
- Organizar o processamento em camadas **Bronze, Silver e Gold**  
- Garantir **qualidade, rastreabilidade e padronização**  
- Extrair **padrões, diferenças operacionais e comportamentos temporais**  
- Responder às perguntas:
  - *Quais padrões se destacam?*
  - *O que diferencia as duas unidades?*
  - *Há picos, sazonalidade ou comportamentos irregulares?*

---

## 🧱 Arquitetura Lakehouse (Medallion)

### 🟤 Bronze – Raw
- Ingestão dos dados brutos sem alterações semânticas  
- Fontes utilizadas:
  - CSV
  - JSON
  - TXT
  - SQLite (`.db`)
- Armazenamento em formato **Parquet**
- Inclusão de metadados de ingestão (timestamp, origem)

### ⚪ Silver – Curated
- Padronização de schema e tipagem  
- Normalização textual  
- Tratamento criterioso de dados faltantes:
  - Imputação apenas em campos descritivos (`categoria`, `subcategoria`)
  - Preservação de nulos estruturais (`unidade`, `timestamp`)
- Validações de consistência e qualidade  
- Dados prontos para análises confiáveis

### 🟡 Gold – Aggregated
- Geração de KPIs e visões analíticas  
- Comparações entre unidades  
- Análises temporais, distribuições e variabilidade  
- Persistência dos resultados para consumo por BI ou dashboards  
- Visualizações estratégicas para suporte à decisão  

---

## 🛠️ Tecnologias Utilizadas

- **Python 3**
- **PySpark**
- **Pandas**
- **Matplotlib**
- **Docker**
- **Google Colab**
- **Google Drive**
- **Parquet**

---

## 📁 Estrutura do Projeto

```
desafio-lakehouse/
│
├── docker/
│   └── Dockerfile
│
├── data/
│   ├── bronze/
│   ├── silver/
│   └── gold/
│
├── notebooks/
│   ├── 01_ingestao_bronze.ipynb
│   ├── 02_tratamento_silver.ipynb
│   ├── 03_validacoes_schema.ipynb
│   ├── 04_analises_gold.ipynb
│
├── insights/
│   └── insights_desafio.pdf
│
└── README.md
```

---

## 📈 Principais Análises Realizadas

- Volume de eventos por unidade, categoria e subcategoria  
- Comparação de eficiência operacional (tempo médio)  
- Distribuição e variabilidade do tempo de processamento  
- Análises temporais (picos, crescimento e estabilidade)  
- Composição percentual de categorias e subcategorias  
- Identificação de gargalos operacionais  

---

## 🧠 Principais Insights (Resumo)

- A **Unidade A** concentra maior volume e apresenta maior eficiência operacional  
- A **Unidade B** possui maior incidência de eventos administrativos e financeiros, com tempos médios mais elevados  
- Não há sazonalidade cíclica clara, mas existem **picos pontuais e crescimento progressivo**  
- Poucas categorias concentram a maior parte dos eventos (efeito Pareto)  
- A variabilidade do tempo de processamento revela **instabilidade maior na Unidade B**

---

## 🔍 Tratamento de Dados Nulos

- Nenhuma imputação é realizada na camada Gold  
- Dados nulos são tratados apenas no momento do consumo (visualização)  
- A Silver preserva a semântica do evento, garantindo governança e rastreabilidade  

---

## ▶️ Como Executar

1. Clonar o repositório  
2. Subir o ambiente Docker (opcional)  
3. Executar os notebooks na ordem:
   1. Bronze  
   2. Silver  
   3. Validações  
   4. Gold  
4. Consultar os arquivos Parquet gerados ou os gráficos finais  

---

## ✅ Conclusão

O projeto atende integralmente aos requisitos do desafio técnico, demonstrando domínio da arquitetura Lakehouse, pipelines de dados, tratamento adequado de qualidade e geração de insights analíticos. A solução é escalável, bem estruturada e alinhada a práticas reais de engenharia e analytics de dados.
