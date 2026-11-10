Tech Challenge Fase 4 - Voice of Customer Intelligence (RAG)
Objetivo

Construir uma solução completa de Retrieval-Augmented Generation (RAG) utilizando a base pública da Olist para permitir consultas inteligentes sobre avaliações de clientes.

O projeto combina:

Engenharia de Dados
NLP (Natural Language Processing)
Embeddings
Bancos Vetoriais
Modelos Generativos (Llama 3)
Avaliação de Recuperação (Retriever Evaluation)
Arquitetura da Solução
Plain Text
CSV Olist
│
▼
Bronze Layer
│
▼
Silver Layer
│
▼
Gold Layer
(Knowledge Base)
│
▼
Embeddings
(MiniLM Multilingual)
│
▼
Vector Database
(ChromaDB / LanceDB)
│
▼
Retriever
│
▼
Llama 3
│
▼
Resposta Baseada em Evidências
Dataset

Base utilizada:

Plain Text
Olist E-Commerce Dataset

Tabelas utilizadas:

Plain Text
customers
orders
order_items
products
payments
reviews

Fonte:

Plain Text
Kaggle Olist Dataset
Camada Bronze

Objetivo:

Armazenar os dados exatamente como recebidos.

Principais atividades:

Ingestão dos CSVs
Conversão para Delta
Persistência no Databricks
Camada Silver

Objetivo:

Garantir qualidade e consistência dos dados.

Validações implementadas:

Data Quality
Plain Text
Valores nulos
Duplicidades
Integridade referencial
Tipos de dados
Relatórios
Plain Text
Data Quality Report
Integrity Report
Camada Gold

Objetivo:

Construir a Base de Conhecimento para o RAG.

Cada documento contém:

Plain Text
Categoria do Produto
 
Score da Avaliação
 
Sentimento
 
Comentário do Cliente

Exemplo:

Plain Text
Categoria do Produto: telefonia
 
Nota da Avaliação: 1
 
Sentimento: NEGATIVO
 
Comentário:
 
Produto chegou muito atrasado e com defeito.
Embeddings

Modelo principal:

Plain Text
paraphrase-multilingual-MiniLM-L12-v2

Motivação:

Plain Text
Suporte nativo ao português
 
Baixo consumo computacional
 
Boa qualidade semântica
 
Amplamente utilizado em RAG

Dimensão:

Plain Text
384 features
Bancos Vetoriais Avaliados
ChromaDB

Características:

Plain Text
Persistência local
Metadados
Busca semântica
Open Source
LanceDB

Características:

Plain Text
Integração Lakehouse
Persistência em Apache Arrow
Metadados
Alto desempenho
Metadados Utilizados

Cada documento armazenado contém:

Python
{
"score": review_score,
"sentimento": sentimento,
"categoria": categoria,
"dias_entrega": dias_entrega
}

Permitindo filtros semânticos como:

Plain Text
Buscar apenas avaliações negativas
 
Buscar apenas categoria telefonia
 
Buscar apenas score = 1
Cache de Perguntas

Implementado cache em memória para evitar buscas repetidas.

Fluxo:

Plain Text
Pergunta
│
├── Cache Hit
│ ↓
│ Resultado Imediato
│
└── Cache Miss
↓
Banco Vetorial
↓
Armazena Cache

Métrica calculada:

Plain Text
Cache Hit Rate

Exemplo:

Plain Text
66,67%
Modelo Generativo

LLM utilizado:

Plain Text
Meta Llama 3.1 8B Instruct

Executado através dos:

Plain Text
Databricks Foundation Models
Pipeline RAG

Fluxo final:

Plain Text
Pergunta
↓
Embedding
↓
Busca Vetorial
↓
Top-K Documentos
↓
Construção do Contexto
↓
Llama 3
↓
Resposta Baseada em Evidências
Exemplos de Perguntas
Plain Text
Quais são os principais problemas relatados pelos clientes?
 
Por que os clientes dão nota 1?
 
Quais elogios aparecem com maior frequência?
 
Quais problemas estão relacionados à entrega?
 
Existe relação entre atraso e avaliações negativas?
Métricas Avaliadas
Retriever
Plain Text
Tempo Médio de Recuperação
 
Distância Média
 
Desvio Padrão
 
Top-K
 
Cache Hit Rate
RAG
Plain Text
Faithfulness
 
Answer Relevancy
 
Context Precision
 
Context Recall
Resultados Obtidos
Plain Text
Base de Conhecimento:
~40.000 documentos
 
Embedding:
paraphrase-multilingual-MiniLM-L12-v2
 
LLM:
Meta Llama 3.1 8B
 
Banco Vetorial:
LanceDB
 
Top-K:
5 a 10 documentos
 
Tempo Médio de Recuperação:
< 1 segundo
 
Cache Hit Rate:
66,67%
Tecnologias Utilizadas
Plain Text
Databricks
 
PySpark
 
Delta Lake
 
Sentence Transformers
 
ChromaDB
 
LanceDB
 
Meta Llama 3.1
 
MLflow
 
Pandas
 
NumPy
Próximas Evoluções
Plain Text
Reranker (BAAI/bge-reranker-base)
 
Avaliação automática com RAGAS
 
Comparação com FAISS
 
Qdrant
 
Hybrid Search
 
Fine-tuning de prompts
 
Dashboard de monitoramento
Conclusão

O projeto demonstra a construção de uma arquitetura moderna de IA Generativa baseada em RAG, passando por todas as etapas de um ambiente produtivo:

Plain Text
Engenharia de Dados
+
Qualidade dos Dados
+
Embeddings
+
Banco Vetorial
+
LLM
+
Avaliação

permitindo transformar avaliações textuais de clientes em conhecimento pesquisável e acionável para análise de experiência do cliente.