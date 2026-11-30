# Assistente de IA com Agentes para Alunos

Agente conversacional que responde dúvidas de alunos de um curso técnico, usando o documento oficial do curso como base de conhecimento.

## O problema

Alunos de cursos EaD têm dúvidas recorrentes sobre regras, disciplinas e avaliação, e as respostas estão espalhadas em um documento longo (o Projeto Pedagógico do Curso). A ideia foi criar um assistente que responda essas perguntas com base no documento oficial, sem inventar regras.

## Como funciona

```
Mensagem do aluno
      │
      ▼
 Guardrail de entrada ──(mensagem inadequada)──► recusa
      │
      ▼
 Agente ReAct (LangGraph)
      │  escolhe a ferramenta/skill certa
      ├──► Skill: perguntas simples
      ├──► Skill: dúvidas sobre o documento do curso ──► RAG (busca híbrida)
      └──► Skill: quadro de disciplinas
      │
      ▼
 Resposta + memória (curto e longo prazo)
```

- **Agente ReAct com LangGraph:** o modelo decide, a cada mensagem, qual ferramenta usar.
- **RAG agêntico:** o documento do curso é dividido em trechos e indexado. A busca é **híbrida** (embeddings + palavra-chave), porque só a busca semântica estava deixando passar trechos importantes.
- **Guardrail de entrada:** filtra mensagens inadequadas antes de chegarem ao agente.
- **Skills:** cada uma com metadados, instruções e anexos próprios, carregados só quando necessários.
- **Memória de curto prazo:** histórico da conversa (InMemorySaver do LangGraph).
- **Memória de longo prazo:** nome do aluno e módulo em que está, salvos em JSON entre sessões.
- **LLM:** `openai/gpt-oss-120b` via Groq.

## Decisões e aprendizados

- Comecei com Gemini, mas troquei para Groq por causa dos limites do plano gratuito e de incompatibilidades de versão das bibliotecas.
- A busca só por embeddings errava perguntas com termos exatos (como regras de nota). Combinar com busca por palavra-chave resolveu.
- Validei as respostas contra o documento real do curso e corrigi regras que o modelo tinha assumido errado (frequência mínima, nota de aprovação, recuperação).

## Como rodar

1. Abra o notebook no Google Colab.
2. Adicione sua chave da Groq nos **Secrets** do Colab com o nome `GROQ_API_KEY`.
3. Faça o upload do PDF do documento do curso quando o notebook pedir.
4. Execute as células em ordem.

## Tecnologias

Python · LangGraph · LangChain · RAG · embeddings · Groq · Google Colab
