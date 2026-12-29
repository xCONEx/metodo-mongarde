# 4. Agentes e modelos

Cada IA tem uma função, para a cota render. Ele avisa: não é recomendação, adapte. [artigo]

| Papel | O que faz | Escolha dele |
|---|---|---|
| Consultor | pesquisa, fluxos, dúvidas, guarda o contexto | modelo Gemini econômico (ele cita "Hydrogen") |
| Construtor ("Bobo Alegre") | põe a primeira versão de pé | Gemini ("Neon") ou ChatGPT, soltos para experimentar |
| Designer ("pintor") | ícones, cards e direção visual | ChatGPT gera os SVGs; um agente aplica [V4 04:00–07:00] |
| Auditor | revisa a lógica e liga as partes, no fim | Claude |
| Assuntos do X | o que está acontecendo lá | Grok |

## Ideias por trás
- Modelo caro onde a decisão é difícil; barato onde o trabalho é braçal. Para aplicar um redesign feito por um modelo forte, ele não passa a um modelo mais fraco. [V4 19:00–20:00]
- Com pouca cota no melhor modelo, deixe-o só para o final. [artigo]
- Poucos agentes: consultor e construtor bastam para começar; designer entra depois. [V3 29:00]
- Dois podem trabalhar em paralelo: um planeja o próximo fluxo enquanto o outro constrói. [V3 24:00]

## Observações
- Os nomes e versões de modelo mudam rápido; use o papel, não o nome.
- O gosto dele por Gemini para pesquisa é opinião, e ele diz isso.
- A ferramenta que aparece nos vídeos é o OpenBot; o método vale em qualquer uma.

## Atualização do fim de dezembro de 2026
Com um modelo forte e cota sobrando, ele largou a divisão em vários agentes e passou a mandar os problemas direto no terminal. A divisão acima continua para quem não tem essa cota. [V7 01:00–03:00, V10 33:00]

## Trocar de ferramenta sem perder o contexto
1. Na ferramenta antiga, peça uma pasta `docs` com readme, instalação, continuação, regras e fluxogramas. [V8 08:00–11:00]
2. Na nova, abra o terminal na pasta do projeto e diga o que é, que ele veio de outro lugar, e peça para ligar o sistema enquanto audita. [V8 09:00–10:00]
3. Antes de desligar o computador: "salve o contexto e onde paramos". [V8 35:00]

## Contexto e memória
- **Um módulo de cada vez.** Pedir tudo junto enche a janela, a compactação descarta decisões e o resultado sai errado. [V10 23:00–26:00, 31:00]
- A cada correção ("esse card é assim"), mande salvar na memória. Ele chama isso de segredo dos resultados dele. [V10 26:00–28:00]
- Escreva pedidos longos em um editor de texto e cole: no terminal, Enter envia. [V8 11:00–12:00]
- Ele recomenda a skill Prompt Master para reorganizar pedidos e gastar menos cota. [V10 19:00–21:00]
