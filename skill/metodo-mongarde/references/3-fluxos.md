# 3. Fluxos e regras de negócio

É a parte que ele mais valoriza: "o que a gente fez aqui é back-end praticamente". [V3 02:00, V4 24:00]

## Como fazer
1. Um fluxograma por pessoa e situação: cliente do delivery, entregador, fechamento, estoque, fornecedor, cliente presencial.
2. Escreva cada passo como pergunta de sim ou não. Ex.: "tem endereço salvo?".
3. Ache o fluxo que falta: depois de cada um, pergunte "o que ainda não pensamos?". [V2 13:00, V3 25:00]
4. Escreva as mensagens que o cliente vai receber, palavra por palavra, e corrija o texto. Ele troca "para hoje" por "para este pedido", porque a mesma pessoa pede várias vezes na noite. [V2 23:00]
5. Dê liberdade ao dono do negócio: valores, taxas e modos de pagamento configuráveis, com um padrão pronto. [V2 08:00, V2 15:00]

## Hábitos que aparecem nos exemplos
- **Códigos, não nomes.** Cada insumo tem um SKU; nomes mudam entre fornecedores, e um acento já quebra a busca. [V3 13:00–16:00]
- **Unidade e embalagem.** O sistema precisa saber se o fornecedor vende unidade, caixa ou fardo. [V3 19:00]
- **Separe o que cada um vê.** Frete grátis para o cliente não muda o valor pago ao entregador. [V2 12:00–17:00]
- **Automatize sem IA o que for regra fixa** (script, automação), para economizar. [V1 12:00]
- **Ação com dinheiro pede aprovação** ou um limite de valor definido pelo dono. [V3 11:00]
- **Menos atrito:** use o que o cliente já tem (localização do WhatsApp) e só peça ajuste no mapa quando houver dúvida. [V2 10:00–11:00]
- **Fila com trava:** o primeiro que aceita leva; os outros são avisados. [V1 19:00]
