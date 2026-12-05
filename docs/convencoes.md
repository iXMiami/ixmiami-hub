# Convenções de trabalho

## Organização
- Conta: **iXMiami** no GitHub. Cada cliente ou marca tem um repositório próprio.
- Estrutura padrão de cada repositório:
  - `README.md`: o que é o projeto, links, tabela "o que tem aqui".
  - `AGENTS.md`: guia curto para ferramentas de IA.
  - `docs/identidade-visual.md` (ou `DESIGN.md`): cores, fontes, logo.
  - `docs/decisoes-e-notas.md`: histórico de decisões, mais novo no topo, com data.
- Esta central (`ixmiami-hub`) tem o índice de todos.

## Prévias e produção
- **Todas as prévias de site = só GitHub Pages.** Link: `https://ixmiami.github.io/<repo>/` (Settings → Pages → `main` / raiz ou pasta `site/` quando o repo assim definir). Repositório público para o Pages grátis. **Nunca usar Netlify para prévia, staging ou preview** — nem projeto novo, nem draft, nem URL `*.netlify.app` de revisão.
- A mesma regra vale para **sites de cliente** (Arkansas VII, Space Coast, Lindell, etc.) e para marcas próprias enquanto estiverem em prévia.
- **Netlify = só produção / projeto final**, e só depois de ok explícito do Marcos. Exemplos de produção: miamiix.one (`miamiixai`, com funções `/api/*`) e miamiversum.com (`miamiversum`). Os repositórios são a fonte; publicar no Netlify sem ok é proibido.
- O Marcos só criou spacecoast1.netlify.app porque ainda não usava o GitHub. Ele guarda a proposta comercial da Space Coast: não sobrescrever.

## Ferramentas
- O Marcos usa o **Grok Build** pelo app **Cursor** do GitHub, instalado com "Only select repositories". Todo repositório novo precisa ser adicionado lá: github.com/settings/installations → Cursor → Configure → Select repositories.
- O Claude trabalha pelo projeto "Space Coast" no claude.ai. Ele não consegue criar repositórios pela API; cria pelo navegador do app Claude no Mac do Marcos (logado como iXMiami), sempre com ok do Marcos.

## Design
- Cada cliente tem identidade própria. Nada de reaproveitar template entre clientes.
- Nunca parecer com a Enso (branco, Inter, azul).
