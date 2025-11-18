# IA para Devs - Rocketseat 🚀

Este repositório contém todos os exemplos de códigos e projetos desenvolvidos durante o curso **IA para DEV** da Rocketseat. Explore implementações práticas de Inteligência Artificial, desde conceitos básicos até aplicações avançadas.

🔗 [Página do Curso](https://app.rocketseat.com.br/journey/ia-para-devs/overview)

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Estrutura do Repositório](#estrutura-do-repositório)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Pré-requisitos](#pré-requisitos)
- [Como Executar](#como-executar)
- [Projetos por Categoria](#projetos-por-categoria)
- [Contribuindo](#contribuindo)

## 🎯 Visão Geral

Este repositório é organizado em módulos que cobrem diferentes aspectos da IA, incluindo:
- Introdução à Inteligência Artificial
- Desenvolvimento de Chatbots
- Sistemas RAG (Retrieval-Augmented Generation)
- Fine-tuning de Modelos
- Agentes de IA
- Engenharia de Prompt

## 📁 Estrutura do Repositório

```
📂 AI-Challenges-for-Devs/
├── 📂 AI-AGENT/                    # Agentes de IA e Automação
│   ├── 📂 Stocks/                 # Sistema de recomendação de ações
│   └── my-first-crew.ipynb        # Primeiro agente CrewAI
├── 📂 Desafio AI-Agent/           # Desafios com Agentes IA
├── 📂 Desafio RAG/                # Desafios com RAG
├── 📂 Desafio fine-tuning/        # Desafios de Fine-tuning
├── 📂 Desenvolvimento Chatbots/   # Chatbots com OpenAI
├── 📂 Introdução à IA/            # Conceitos fundamentais
│   ├── 📂 AI-Applying/            # Aplicações práticas
│   └── 📂 AI-Creating/            # Criação de modelos
├── 📂 Prompt Engineering/         # Engenharia de Prompt
├── 📂 RAG Avançado/               # Sistemas RAG avançados
├── 📂 RAG Code Review/            # RAG para revisão de código
├── 📂 RAG documentos PDF/        # RAG com documentos PDF
└── 📂 SimpleRagDeploy/           # Deploy de RAG com Docker
```

## 🛠️ Tecnologias Utilizadas

### Linguagens e Frameworks
- **Python 3.12** - Linguagem principal
- **Jupyter Notebook** - Desenvolvimento interativo
- **Streamlit** - Interface web para chatbots

### Bibliotecas de IA
- **OpenAI API** - Modelos GPT e embeddings
- **LangChain** - Framework para aplicações LLM
- **CrewAI** - Framework para agentes de IA
- **ChromaDB** - Banco de dados vetorial
- **Transformers** - Modelos Hugging Face

### Ferramentas de Desenvolvimento
- **Docker** - Containerização
- **AWS Lambda** - Deploy serverless
- **Pandas** - Manipulação de dados
- **NumPy** - Computação numérica

## 📋 Pré-requisitos

- Python 3.8 ou superior
- pip (gerenciador de pacotes Python)
- OpenAI API Key
- Docker (opcional, para deploy)

## 🚀 Como Executar

### 1. Clone o repositório
```bash
git clone https://github.com/FabricioHiury/AI-Challenges-for-Devs.git
cd AI-Challenges-for-Devs
```

### 2. Configure as variáveis de ambiente
Crie um arquivo `.env` com sua chave da OpenAI:
```
OPENAI_API_KEY=sua-chave-api-aqui
```

### 3. Instale as dependências
Para cada projeto, navegue até o diretório correspondente e execute:
```bash
pip install -r requirements.txt
```

### 4. Execute os projetos
- **Notebooks Jupyter**: `jupyter notebook nome-do-arquivo.ipynb`
- **Scripts Python**: `python nome-do-arquivo.py`
- **Aplicações Streamlit**: `streamlit run nome-do-arquivo.py`

## 📚 Projetos por Categoria

### 🤖 Agentes de IA
- **[AI-AGENT/Stocks](AI-AGENT/Stocks/)** - Sistema de recomendação de ações usando CrewAI
- **[Desafio AI-Agent](Desafio%20AI-Agent/)** - Desafios práticos com agentes inteligentes

### 💬 Chatbots
- **[Desenvolvimento Chatbots](Desenvolvimento%20Chatbots/)** - Chatbot médico com Streamlit e OpenAI

### 🔍 Sistemas RAG
- **[Desafio RAG](Desafio%20RAG/)** - Implementações básicas de RAG
- **[RAG Avançado](RAG%20Avançado/)** - RAG com técnicas avançadas (parent, rerank)
- **[RAG Code Review](RAG%20Code%20Review/)** - Sistema de revisão de código com RAG
- **[RAG documentos PDF](RAG%20documentos%20PDF/)** - Processamento de documentos PDF
- **[SimpleRagDeploy](SimpleRagDeploy/)** - Deploy de RAG com Docker e AWS Lambda

### 🎯 Fine-tuning
- **[Desafio fine-tuning](Desafio%20fine-tuning/)** - Fine-tuning de modelos
- **[fine-tuning](fine-tuning/)** - Fine-tuning avançado com BERT

### 🧠 Introdução à IA
- **[Introdução à IA/AI-Applying](Introdução%20à%20IA/AI-Applying/)** - Aplicações práticas de IA
- **[Introdução à IA/AI-Creating](Introdução%20à%20IA/AI-Creating/)** - Criação de modelos de IA

### ✍️ Engenharia de Prompt
- **[Prompt Engineering](Prompt%20Engineering/)** - Técnicas de engenharia de prompt

## 🐳 Deploy com Docker

O projeto [SimpleRagDeploy](SimpleRagDeploy/) inclui um Dockerfile completo para deploy em produção:

```bash
cd SimpleRagDeploy
docker build -t rag-app .
docker run -p 8080:8080 rag-app
```

## 📖 Aprendizado

Cada diretório contém:
- **Código fonte** - Implementações prontas para uso
- **Requirements.txt** - Dependências do projeto
- **Documentação inline** - Explicações detalhadas no código
- **Exemplos de uso** - Demonstrações práticas

## 🤝 Contribuindo

1. Faça um Fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

---