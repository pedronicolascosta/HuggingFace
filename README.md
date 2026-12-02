# 💻 LLM Agent de Análise de Sentimentos Pós-Atendimento (Hugging Face) <br>
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/aa3f7908-6636-4f13-b19f-2e4a882593e1" />
<br>
🏫 Universidade Municipal de São Caetano do Sul - USCS<br>
👨‍🏫 Professor: <a href="http://lattes.cnpq.br/2608694044447480">Fabio Rezende de Souza</a><br>
🤓 Autor: <a href="https://github.com/pedronicolascosta">Pedro Nicolas Costa</a><br>

## Atividade da **Semana #10 (Sala e Laboratório)** — exploração da plataforma **Hugging Face** com foco no tópico **2) LLM Agents**.

## O Problema e a Solução

Com a adoção em larga escala de chatbots de Inteligência Artificial, empresas acumulam milhares de atendimentos encerrados sem conseguir medir, de forma automatizada e contextual, se a experiência do usuário foi **positiva**, **neutra** ou **negativa** — nem o motivo desse resultado.

A solução desenvolvida é um **LLM Agent** em Python voltado para auditoria pós-atendimento. Ele recebe transcrições encerradas identificadas por ID (`aa1`, `aa2`, `aa3`), aciona uma ferramenta especializada da Hugging Face para classificar o sentimento das falas do usuário, avalia o contexto real da interação (como mudança de humor ou sarcasmo) e devolve um **JSON estruturado** com o sentimento final, nível de confiança e resumo da conversa.

---

## Arquitetura e Tecnologias

* **Ambiente:** Python no Google Colab (GPU T4)
* **Orquestração do Agente:** `ToolCallingAgent` da biblioteca oficial `smolagents` (Hugging Face)
* **LLM Orquestrador:** `Qwen/Qwen2.5-3B-Instruct` carregado localmente via `TransformersModel`
* **Ferramenta (Tool) de Sentimento:** `lxyuan/distilbert-base-multilingual-cased-sentiments-student` via `transformers` (`pipeline`)

> **Decisão técnica:** Inicialmente testado com `CodeAgent`, o agente foi migrado para `ToolCallingAgent` para evitar contradições lógicas geradas em código Python pelo modelo 3B e garantir estabilidade no retorno estruturado.

---

## Exemplo de Saída

```json
{
  "conversationId": "aa1",
  "sentimento": "Positivo",
  "confianca": "66.92%",
  "resumo": "O usuário expressou satisfação ao obter sucesso no acesso à fatura"
}
