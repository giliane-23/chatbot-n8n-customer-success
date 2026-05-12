# 🤖 Chatbot de Automação para Customer Success

Projeto desenvolvido utilizando n8n, Google Sheets e IA via API da Groq com foco em automação de atendimento e melhoria da comunicação com usuários.

---

# 📌 Objetivo

Automatizar respostas para dúvidas recorrentes utilizando uma base estruturada de conhecimento e uma camada de IA para humanização das mensagens.

---

# ⚙️ Tecnologias utilizadas

- n8n
- Google Sheets
- JavaScript
- Groq API
- ChatGPT e Google Gemini como apoio no desenvolvimento

---

# 🧠 Funcionamento da solução

O fluxo funciona da seguinte forma:

1. O usuário envia uma mensagem no chatbot
2. O n8n captura a entrada
3. O sistema consulta uma base no Google Sheets
4. A resposta encontrada é enviada para a IA
5. A IA reescreve a mensagem de forma humanizada
6. A resposta final retorna ao usuário

---

# 🎯 Papel da IA no fluxo

A IA foi configurada para atuar exclusivamente como uma camada de reformulação textual.

### Regras aplicadas:
- Não inventar informações
- Manter fidelidade total à base
- Melhorar clareza e naturalidade da comunicação
- Utilizar linguagem amigável e profissional

---

# 📈 Aplicação em Customer Success

A solução reduz atendimentos repetitivos relacionados a:
- acesso
- senha
- suporte inicial
- dúvidas operacionais

Com isso, a equipe pode focar em casos mais complexos e estratégicos.

---

# 🖼️ Fluxo da automação

## Workflow no n8n
![Workflow](./n8n.png)

---

## Base de conhecimento no Google Sheets
![Google Sheets](./Google%20Sheets.png)

---

# 📂 Estrutura do projeto

```bash
.
├── My workflow.json
├── n8n.png
├── Google Sheets.png
└── Explicação ChatBot.pdf
```

---

# 🎥 Demonstração em vídeo

O vídeo demonstrando o funcionamento completo da automação está disponível no Google Drive:

(https://drive.google.com/file/d/1cNifXYSocqyYq6PRb4-3wM6wrDrOI_pM/view?usp=drive_link)

---

# 👩‍💻 Desenvolvido por

Giliane Rodrigues Ribeiro de Araújo
