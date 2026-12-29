# metodo-mongarde

Skill para criar produtos com IA pelo método do [Matheus Mongarde](https://www.youtube.com/@mongarde/videos): da ideia no papel à divulgação, uma fase de cada vez.

> **"Nunca pelo código, sempre pela lógica."**

Feita a partir de 11 vídeos públicos e de um artigo dele, lidos em dezembro de 2026. Texto próprio; não é material oficial.

## O método

```mermaid
flowchart LR
    A[1. Ideia e escopo] --> B[2. Consultor] --> C[3. Fluxos e regras] --> D{Aprovado?}
    D -- não --> C
    D -- sim --> E[4 e 5. Agentes e construção] --> F[6. Visual] --> G[7. Revisão] --> H[8. Divulgação]
    G -- lógica não fecha --> C
```

| Fase | O principal | Guia |
|---|---|---|
| 1. Ideia e escopo | uma página escrita, sem prompt gigante, com uma só espinha amarrada | [abrir](skill/metodo-mongarde/references/1-ideia-escopo.md) |
| 2. Consultor | um agente econômico que pesquisa e guarda o contexto | [abrir](skill/metodo-mongarde/references/2-consultor.md) |
| 3. Fluxos e regras | um fluxograma por pessoa, com perguntas de sim ou não | [abrir](skill/metodo-mongarde/references/3-fluxos.md) |
| 4. Agentes e modelos | quem pesquisa, quem constrói, quem desenha, quem audita | [abrir](skill/metodo-mongarde/references/4-agentes-modelos.md) |
| 5. Construção | aproveitar o que já existe, conferindo a licença | [abrir](skill/metodo-mongarde/references/5-construcao.md) |
| 6. Visual | contexto, referência e onde quer chegar | [abrir](skill/metodo-mongarde/references/6-visual.md) |
| 7. Revisão | conferir se a lógica fecha e testar | [abrir](skill/metodo-mongarde/references/7-revisao.md) |
| 8. Divulgação e infra | construir em público, projeto aberto, custo zero | [abrir](skill/metodo-mongarde/references/8-divulgacao-infra.md) |
| 9. Página que vende | curta, direcional, com depoimento real | [abrir](skill/metodo-mongarde/references/9-pagina-que-vende.md) |

[Estudos de caso](skill/metodo-mongarde/references/estudos-de-caso.md): o sistema de restaurante (entrega, endereço, estoque, salão) e o Carteirada.

## Instalar

```bash
git clone https://github.com/xCONEx/metodo-mongarde.git
cp -R metodo-mongarde/skill/metodo-mongarde ~/.claude/skills/
```

Abra uma conversa nova para a skill aparecer.

## Usar

> Tenho uma ideia de sistema para oficina mecânica. Use o método Mongarde.

> Seja o meu consultor: o que acha dessa ideia e onde mora o perigo?

> Desenhe os fluxos do delivery antes de escrever código.

> Divida esse projeto entre os modelos para eu não estourar a cota.

A IA descobre em que fase você está, abre só aquele guia e espera o seu "sim" antes de construir.

## Exemplo de entrada

```text
Ideia: sistema para negócios locais
Segmentos: pizzaria, hamburgueria, restaurante
Desejável: fluxo de trabalho não amarrado
Amarrado: cliente pede → atende → vende → desconta do estoque → despacha
Fluxo avançado: resumo do dia e pedido ao fornecedor
```

## Fontes e limites

- Os guias indicam vídeo e minuto, como `[V2 05:00]`. A lista está em [fontes.md](skill/metodo-mongarde/references/fontes.md).
- As transcrições vieram de legendas automáticas e podem ter palavra errada.
- A análise é da fala; o que aparece só na tela não foi analisado.
- O passo de testes da fase 7 é complemento desta skill, não do autor.
- Ficou de fora a sugestão do artigo sobre esconder que um vídeo foi feito com IA.
- Nomes e versões de modelos mudam rápido: use o papel de cada um.

## Skill relacionada

[estilo-mongarde](https://github.com/xCONEx/estilo-mongarde): o visual das telas no estilo dele.

## Créditos

Método de [Matheus Mongarde](https://x.com/mongarde) ([GitHub](https://github.com/matheusmongarde)). As transcrições são cópia local para estudo e não fazem parte do repositório.
