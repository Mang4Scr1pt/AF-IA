# AF-IA
Criado para entrega de tarefa da mateira de IA
Atividade Semana #10 - RAG com Hugging Face

Aplicação prática de **RAG (Retrieval-Augmented Generation)** desenvolvida em Python utilizando as bibliotecas `sentence-transformers`, `transformers` e `faiss-cpu` do ecossistema Hugging Face.

## Sobre o Projeto
O projeto resolve o problema de consulta a bases de conhecimento privadas (políticas internas de uma empresa) sem a necessidade de retreinamento de LLMs. O sistema vetoriza documentos locais, recupera os trechos mais relevantes por similaridade semântica e injeta o contexto no prompt de um modelo gerador.

## Arquivos do Repositório
- `rag_huggingface.ipynb`: Notebook Python executável com todo o código e saídas.
- `apresentacao_rag.pdf`: Slides explicando o problema, arquitetura e resultados.

## Integrantes do Grupo
- Seu Nome Completo (RA: XXXXXXX)
- *(Adicione os demais integrantes aqui, caso seja em grupo)*

## Referências
- Hugging Face Transformers Documentation: https://huggingface.co/docs/transformers
- Sentence-Transformers Library: https://huggingface.co/sentence-transformers
- Modelo de Embeddings: `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`
- Modelo Gerador: `google/flan-t5-base`
