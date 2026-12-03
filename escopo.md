# Escopo do Produto — Organizador de Tarefas

## Problema
Ajudar iniciantes a organizar tarefas por prioridade,
acompanhar progresso e usar IA com confirmação humana.

## Telas Base (Módulo 2 → React → Full Stack)
1. web/index.html — Home, resumo, filtros e lista.
2. web/nova-tarefa.html — Formulário acessível (A11y).
3. web/assistente.html — Mini-RAG + ação confirmada.

## Regras de Negócio Essenciais
- Título obrigatório (mín. 3 chars, sem espaços vazios).
- Prioridades aceitas: BAIXA, MEDIA ou ALTA.
- Operações imutáveis (preparo para React e Vitest).
