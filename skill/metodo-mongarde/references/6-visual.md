# 6. Visual

Fórmula dele: **contexto + referência + onde quer chegar**. [V4 08:00, 18:00]

## Passo a passo
1. Peça ao consultor o contexto do projeto. [V4 03:00]
2. Leve o contexto a um gerador de ideias de UI (ele usa ChatGPT):

   > Esse é o contexto do meu projeto: (cole). Preciso construir cards com identificação com o meu projeto. Preciso de ícones e representações que vão dentro dos cards, composição, estrutura e tudo mais. Gere um arquivo .zip com vários arquivos .svg prontos para eu colar no Claude Code.

   (Prompt publicado por ele na descrição do vídeo 4.)
3. Pesquise a tela em inglês no Google (ex.: "restaurant dashboard UI design"), tire print de uma boa e peça: "consegue aplicar algo melhor do que isso no meu projeto?". [V4 07:00–08:00]
4. Diga onde quer chegar, com o que você não quer junto. Ex.: mostrou um card de cor chapada e disse que quer cards com composição. [V4 11:00–12:00]
5. Anexe o pacote de SVGs e mande aplicar. Guarde o "antes" para comparar. [V4 13:00]
6. Separe os desenhos dos textos e números, para os dados reais entrarem sem editar ilustração. [V4 07:00]

## Detalhes que ele cobra
Traço limpo, composição, tipografia e cores pensadas; ícones próprios; gráficos revistos; modo claro e escuro. [V4 12:00, 21:00]

A referência serve de direção. Não copie marca, texto ou tela de outro produto.

Tema pronto no estilo dele: skill `estilo-mongarde`.

## Tirar a cara de IA [V8]
- Entregue ferramentas como referência: ícones prontos ([Lucide](https://github.com/lucide-icons/lucide), [Tabler](https://github.com/tabler/tabler-icons), [Phosphor](https://github.com/phosphor-icons/core)), a skill [antiwebslop](https://github.com/cesaroeduardo/antiwebslop), a skill `estilo-mongarde` e prints de telas boas. [V8 18:00–23:00]
- Diga o que não quer: emoji como ícone, card solto ou só empilhado, cor neon. Diga o que quer: composição dentro do card e tudo conectado. [V8 21:00–27:00]
- Descreva o público e o que ele exige (ex.: idosos pedem letra grande e contraste). Ele conta que declara esse público para afastar o neon; pedir a restrição direto também funciona. [V8 24:00–27:00, 31:00]
- Não mande ler uma biblioteca inteira de skill só para achar um ícone: gasta cota. Aponte o que usar. [V8 32:00–34:00]
- Edite ajustes pequenos em um editor visual, sem gastar cota (ele usa o [PageCraft](https://github.com/matheusmongarde/pagecraft)). [V8 18:00, V11 17:00]

## Imagens
Para ilustração, transforme uma foto de referência em pintura e gere **todas as peças no mesmo chat**, inclusive a versão de celular, para manter o conjunto. Ele usa o Gemini. [V10 34:00–38:00]
