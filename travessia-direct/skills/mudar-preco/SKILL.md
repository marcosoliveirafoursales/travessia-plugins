---
name: mudar-preco
description: Muda preço, parcelas, formas de pagamento, link de compra ou monta uma promoção com data para começar e acabar em um produto do Travessia, e o preço novo aparece em todas as páginas. Use quando falarem de preço, promoção, desconto, oferta, lote, checkout, Black Friday, abrir ou fechar vendas e lista de espera.
---

# Preço e oferta

O preço mora no cadastro e todas as páginas leem de lá. Nunca escreva preço na página.

1. Chame `ver_produto` (ou `listar_produtos`) e diga como está hoje: de, por, parcelas e até quando.
2. Junte os dados da oferta: preço cheio (de), preço da oferta (por), parcelas e valor da parcela, formas de pagamento, link do checkout, início e fim. Não calcule parcela por conta própria: o valor certo está na plataforma de venda.
3. A plataforma de venda acompanha: ao publicar, o admin cria lá uma oferta com o preço novo e troca o link sozinho. O link antigo da plataforma continua vendendo pelo preço de antes; avise a pessoa. Para divulgar, use o `linkDeVenda` do produto, que leva sempre à oferta atual.
4. `criar_oferta`:
   - promoção com prazo: oferta nova com `inicio` e `fim`. Quando acabar, o preço normal volta sozinho, se a oferta normal continuar publicada;
   - mudança definitiva: mude a oferta normal.
5. Mostre um resumo em tabela: hoje e depois. Chame `publicar_oferta`, mostre as páginas que mudam e peça o sim.
6. Confirme com o código. Depois, rode `simular_compra` para provar que o link novo funciona. Na hora ou na data marcada, as páginas no ar se atualizam sozinhas.

Datas sempre com o fuso de Brasília (`-03:00`). "Até dia 31" quer dizer `2026-12-31T23:59:00-03:00`; confirme a hora com a pessoa.

Fechar vendas ou abrir lista de espera: `definir_produto` com `vendas` e `linkDaEspera`. Isso vale na hora e pede confirmação.

Contagem regressiva só com prazo de verdade. Nada de urgência falsa.
