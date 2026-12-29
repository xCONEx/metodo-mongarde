# Estudos de caso

## Rota Comanda (restaurante) — série em andamento [V1 a V4]

**Base:** cliente pede → IA atende e vende → desconta do estoque → despacha.

**Entrega**
1. Pedido entra em preparo.
2. Há entregador próprio livre? Recebe no WhatsApp. Senão, resumo curto no grupo de parceiros.
3. O primeiro que aceita trava a corrida e recebe endereço e valor no privado.
4. Responde "entregue" ou "devolvido"; o status fecha e a taxa é somada.

**Endereço**
1. Há endereço salvo? Pergunte se é ele "para este pedido".
2. Outro ou nenhum: aceite localização do WhatsApp ou endereço escrito.
3. Ponto exato encontrado no mapa? Calcule. Em dúvida, envie link para arrastar o pino.
4. Taxa = saída + km de rua × valor por km, com mínimo; tudo configurável. Nunca em linha reta.
5. Cliente com frete grátis não vê valor; o entregador recebe mesmo assim.

**Fechamento do entregador:** por corrida, por noite, por hora, ou da casa (só produtividade e comissão). Resumo vai ao financeiro, que confere e paga.

**Estoque e compras**
1. Três níveis: normal, acabando, acabou.
2. Cada insumo tem SKU; cada fornecedor tem lista com preço, disponibilidade e formato (unidade, caixa, fardo).
3. Ordena por preço ou rapidez; faltou no primeiro, completa com o próximo, considerando frete mínimo.
4. Dono aprova; automático só até um limite.

**Salão:** WhatsApp, QR code na mesa, totem, balcão ou garçom usam o mesmo estoque e a mesma cozinha. Comanda digital liga e desliga. Sem app nem cadastro para o cliente. No pico: fila por setor, reserva de estoque na hora e prazo automático.

## Carteirada (investimentos) — [V5, V1 00:00]

App grátis e aberto, local. Áreas: início com resumo, notícias e impacto de crises na carteira em reais; carteira com posições, proventos, metas, imposto; oportunidades, mercado, trader, estratégias e alertas.

Lições: mostrar como cada número é calculado; assumir limites (sem API oficial de cotação ao vivo); funcionar primeiro e arrumar o visual depois; aceitar pedidos da comunidade.

## Antes e depois de um painel [V4]

Painel com cara genérica → contexto + referência do Google + destino + pacote de SVGs → direção visual nova na primeira rodada, ainda com botões sem funcionar.

## Rota Comanda, continuação [V7, V8, V10, V11]
1. Atendimento ganhou a conversa de WhatsApp importada do ZapFlow.
2. Os 11 fluxogramas viraram a aba Automações, editável.
3. O projeto saiu do OpenBot para o Codex com uma pasta `docs`.
4. Redesign com skills de ícones e referências: composição nos cards e logo.
5. A auditoria das 5 perguntas levou a clientes, cozinha, entregas, equipe, financeiro e relatórios. Construídos de uma vez, ele avisa que pode ter saído errado e pretende ir módulo a módulo.
6. Página de venda curta, com o produto no hero e simulação de pedido. Ainda com erro no carrinho.

## Fila única da cozinha
Balcão, mesa e totem precisam chegar na mesma fila da cozinha; um kanban com colunas por etapa anda sozinho, sem arrastar. [V7 18:00–21:00]
