# interview-chatbot
Interview Chatbot developed with 365 Careers LLM Engineering Course
# 💬 AI Interviewer Chatbot

Este projeto é um simulador de entrevistas de emprego baseado em Inteligência Artificial, desenvolvido para proporcionar uma experiência realista de preparação para processos seletivos. O chatbot assume o papel de um executivo de RH, conduzindo entrevistas personalizadas e fornecendo feedback técnico e comportamental.

> **Nota Acadêmica**: Este projeto foi desenvolvido como parte prática do curso **LLM Engineering** da plataforma **365 Careers**.

## 🚀 Funcionalidades

*   **Customização de Perfil**: Coleta dinâmica de nome, experiência e habilidades técnicas do candidato.
*   **Contexto Corporativo**: Simula entrevistas para empresas líderes de mercado (Amazon, Meta, Spotify, etc.) em diferentes níveis de senioridade (Junior, Mid-level, Senior).
*   **Interatividade via LLM**: Utiliza o modelo `gpt-4o` da OpenAI para gerar perguntas dinâmicas baseadas no histórico do usuário.
*   **Loop de Feedback**: Ao final de 5 interações, o sistema gera uma pontuação de 1 a 10 e uma análise detalhada da performance.
*   **Gerenciamento de Sessão**: Implementação robusta utilizando `st.session_state` para manter a persistência do chat e do formulário.

## 🛠️ Tecnologias Utilizadas

*   **Python**: Linguagem base do projeto.
*   **Streamlit**: Framework principal para a interface de usuário (UI).
*   **OpenAI API (GPT-4o)**: Motor de inteligência artificial para o chat e avaliação de feedback.
*   **Streamlit JS Eval**: Integração com JavaScript para gerenciamento de reinício da aplicação.

## 📋 Pré-requisitos

Você precisará de uma chave de API da OpenAI para executar este projeto.

1.  Clone este repositório:
    ```bash
    git clone [https://github.com/seu-usuario/seu-repositorio.git](https://github.com/seu-usuario/seu-repositorio.git)
    
Instale as dependências necessárias:

Bash
pip install streamlit openai streamlit-js-eval


## ⚙️ Configuração de Segurança

Este projeto utiliza o sistema de segredos do Streamlit para proteger a chave da API. Crie um arquivo `secrets.toml` dentro de uma pasta chamada `.streamlit/` na raiz do seu projeto:

```toml
# .streamlit/secrets.toml
OPENAI_API_KEY = "sua_chave_da_openai_aqui"
Importante: O arquivo .streamlit/secrets.toml deve estar listado no seu .gitignore para evitar o vazamento de credenciais em repositórios públicos.

🏃 Como Executar
Para iniciar o chatbot localmente, execute o seguinte comando no terminal:

Bash
streamlit run app.py
Desenvolvido por Thiago

Foco em Engenharia de Dados, MLOps e Desenvolvimento com Rust.
