# Rodolfo Vinicius Cima Takemoto

*[Read in English](README.md)*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Rodolfo%20Takemoto-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rodolfo-takemoto-463386228/)
[![GitHub](https://img.shields.io/badge/GitHub-aj1no-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/aj1no)

Estudante de Ciência de Dados na **FATEC Jundiaí** com foco em **Engenharia de Dados**, **Aprendizado de Máquina (Machine Learning)**, **Processamento de Linguagem Natural (PLN)** e **Data Warehousing**. Projeto e desenvolvo pipelines de dados de ponta a ponta, arquiteturas Lakehouse, sistemas RAG e soluções aplicadas de ML/OCR com forte compromisso com arquitetura limpa, reprodutibilidade e qualidade de dados.

---

## Stack Técnica

- **Linguagens:** Python, SQL, R, JavaScript, HTML, CSS
- **Engenharia de Dados, Cloud & Data Warehousing:** Databricks (Lakeflow, Unity Catalog, Delta Lake), Apache Spark (PySpark), Oracle Cloud Infrastructure (OCI), DuckDB, PostgreSQL, Modelagem Dimensional (Star Schema, SCD Type 2), Arquitetura Medalhão
- **Machine Learning, Deep Learning & PLN:** scikit-learn, LightGBM, PyTorch, PyTorch Lightning, Hugging Face Transformers (`BERT`, `T5`/`PTT5`), FAISS, Oracle AI Vector Search, Sentence-Transformers, Kraken / PP-OCRv6, Tesseract, Google Cloud Vision, Gemini API
- **Backend, APIs & Analytics:** FastAPI, Celery, Redis, Pandas, NumPy, Plotly, Matplotlib, Seaborn
- **DevOps & Ferramentas:** Docker, Docker Compose, Nginx, GitHub Actions (CI/CD), Pytest, Jupyter Notebook, RStudio

---

## Certificações & Credenciais

### Oracle
- **Oracle Cloud Infrastructure 2025 Certified Data Science Professional** *(out. 2025)*
- **Oracle AI Vector Search Certified Professional** *(out. 2025)*
- **Oracle Cloud Infrastructure 2025 Certified Generative AI Professional** *(ago. 2025)*
- **Oracle Cloud Infrastructure 2025 Certified AI Foundations Associate** *(ago. 2025)*

### Databricks
- **Academy Accreditation — Databricks Fundamentals** *(out. 2026 · ID: `196446398`)*
- **Academy Accreditation — Generative AI Fundamentals** *(out. 2026 · ID: `196768019`)*
- **Academy Accreditation — AI Agent Fundamentals** *(out. 2026 · ID: `196769178`)*
- **Knowledge Badge — DevOps Essentials for Data Engineering** *(out. 2026 · ID: `196779677`)*
- **Knowledge Badge — Build Data Pipelines with Lakeflow Spark Declarative Pipelines** *(mar. 2026 · ID: `178455519`)*
- **Knowledge Badge — Deploy Workloads with Lakeflow Jobs** *(mar. 2026 · ID: `178462117`)*
- **Knowledge Badge — Data Ingestion with Lakeflow Connect** *(jan. 2026 · ID: `173178122`)*

### Outras Credenciais
- **Cisco** — Data Analytics Essentials *(abr. 2026)*
- **Huawei** — Trilha Python: Módulos Básico, Intermediário e Avançado — 96h *(nov. 2024)*

*Os links de verificação de todas as credenciais estão disponíveis no [LinkedIn](https://www.linkedin.com/in/rodolfo-takemoto-463386228/details/certifications/).*

---

## Projetos em Destaque

### Engenharia de Dados & Plataformas Analíticas
- **[databricks-cnpj-lakehouse](https://github.com/aj1no/databricks-cnpj-lakehouse):** Lakehouse em larga escala no Databricks implementando Arquitetura Medalhão (Bronze/Silver/Gold) e Star Schema (Kimball) sobre **mais de 55 milhões de registros de CNPJ da Receita Federal**, utilizando PySpark, Delta Lake (`MERGE`, `Z-ORDER`), Unity Catalog e Databricks Workflows.
- **[carnaval-analytics](https://github.com/aj1no/carnaval-analytics):** Plataforma de conhecimento e análise de dados do Carnaval Paulista combinando OCR Híbrido (Tesseract + Google Cloud Vision), Data Warehouse em DuckDB, API REST em FastAPI, dashboards em Plotly e CLI de revisão humana (política Zero Mock).
- **[fiscaliza-jundiai](https://github.com/aj1no/fiscaliza-jundiai):** Pipeline de dados públicos e painel de transparência municipal construído com FastAPI, Celery, Redis, PostgreSQL e Gemini API, com camadas Bronze/Silver/Gold, níveis de confiabilidade e reconciliação financeira automatizada.
- **[energy-sustainability-dw](https://github.com/aj1no/energy-sustainability-dw):** Data Warehouse dimensional completo (Star Schema + SCD Type 2) desenvolvido com DuckDB, SQL e Python para análise histórica da transição energética global.

### IA Aplicada, PLN & Visão Computacional
- **[paleographia-htr](https://github.com/aj1no/paleographia-htr):** Plataforma web aberta para transcrição assistida de manuscritos históricos de Jundiaí dos séculos XVII a XIX (`v1.0.0`), combinando FastAPI, inferência isolada em Docker (Kraken + PP-OCRv6 ajustado), exportação em PAGE XML e revisão humana rastreável.
- **[docmind-rag-assistant](https://github.com/aj1no/docmind-rag-assistant):** Backend de Retrieval-Augmented Generation (RAG) com FastAPI, FAISS, Sentence-Transformers e Gemini API para busca semântica e respostas fundamentadas sobre documentação técnica.

---

## Estudos Selecionados em Machine Learning & PLN

- **[ML1_Atividade_Final_LightGBM](https://github.com/aj1no/ML1_Atividade_Final_LightGBM):** Modelagem de risco de inadimplência de crédito e calibração de limiar sensível a custo financeiro com LightGBM, comparado com SVM (RBF), Random Forest, Árvores de Decisão, K-NN e Naive Bayes.
- **[PLN_Atividade_Extra_2_2_Chatbot_Bert](https://github.com/aj1no/PLN_Atividade_Extra_2_2_Chatbot_Bert) & [PLN_Atividade_Extra_2_1_Chatbot_Classico](https://github.com/aj1no/PLN_Atividade_Extra_2_1_Chatbot_Classico):** Chatbots de classificação de intenções em domínio fechado no dataset BANKING77 comparando fine-tuning de `BERT-Mini` contra `TF-IDF + LinearSVC`, incluindo análise de erros e fallback fora do domínio (OOD).
- **[PLN_Atividade_Extra_T5](https://github.com/aj1no/PLN_Atividade_Extra_T5):** Fine-tuning supervisionado do modelo PTT5 (`T5`) com PyTorch Lightning no dataset OPUS-100 para tradução automática inglês–português avaliada com SacreBLEU.
- **[state-of-data-salary-prediction](https://github.com/aj1no/state-of-data-salary-prediction):** Pipeline supervisionado livre de vazamento de dados (*data leakage*) para classificação da faixa salarial de profissionais de dados no Brasil com base na pesquisa State of Data Brazil.
- **[statistical-learning-theory](https://github.com/aj1no/statistical-learning-theory):** Portfólio prático de modelagem estatística em R cobrindo seleção de atributos, otimização de limiar via curvas ROC / Índice de Youden, árvores podadas e regressão multinomial.

---

*Todos os repositórios seguem o padrão bilíngue de documentação (`README.md` em inglês + `README.pt-br.md` em português). Confira meus repositórios abaixo ou conecte-se comigo pelo [LinkedIn](https://www.linkedin.com/in/rodolfo-takemoto-463386228/).*
