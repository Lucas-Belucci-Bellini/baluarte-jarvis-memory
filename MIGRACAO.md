# Inventário de migração — baluarte-jarvis-memory

> Gerado em 2026-08-01 a partir de `Lucas-Belucci-Bellini/Projeto-Baluarte`.
> **13 arquivos** em 13 grupos.

Esta lista não é um chute: cada padrão abaixo foi expandido contra a árvore real do
monólito por `gerar-nexus.py` (em `baluarte-docs`), que aborta se um padrão não casar
com nada. Se um arquivo sumiu do monólito, a próxima geração falha em vez de mentir.

O que a lista **não** garante: que o recorte por domínio esteja perfeito. Alguns
arquivos servem a dois domínios e a fronteira final só aparece quando a extração
acontecer de verdade. Divergiu? Corrija na tabela do gerador, não à mão aqui.

## Ordem de trabalho

1. Extrair os arquivos abaixo do monólito preservando o histórico (`git filter-repo`
   ou `git subtree`), não copiar e colar.
2. Ajustar os imports que atravessam a fronteira do domínio — cada um deles é uma
   dependência que precisa aparecer no `contrato.json`.
3. Fazer o domínio rodar isolado.
4. Registrar no orquestrador e validar no navegador.
5. Só então remover a cópia antiga do monólito.

## Arquivos mapeados

### `src/pages/memoria.js`

- `src/pages/memoria.js`

### `src/pages/cerebro.js`

- `src/pages/cerebro.js`

### `src/utils/jarvis-memory.js`

- `src/utils/jarvis-memory.js`

### `src/utils/jarvis-recall.js`

- `src/utils/jarvis-recall.js`

### `src/utils/jarvis-repo-memory.js`

- `src/utils/jarvis-repo-memory.js`

### `src/utils/memory-ml.js`

- `src/utils/memory-ml.js`

### `src/core/memory-cloud.js`

- `src/core/memory-cloud.js`

### `api/memory.py`

- `api/memory.py`

### `src/data/cerebro.json`

- `src/data/cerebro.json`

### `supabase/migrations/20260624213205_knowledge_notes.sql`

- `supabase/migrations/20260624213205_knowledge_notes.sql`

### `supabase/migrations/20260624213215_memories.sql`

- `supabase/migrations/20260624213215_memories.sql`

### `src/styles/memoria.css`

- `src/styles/memoria.css`

### `src/styles/cerebro.css`

- `src/styles/cerebro.css`

## Dependências declaradas

- `baluarte-jarvis-core`
- `baluarte-data`

## Domínios que dependem deste

— nenhum
