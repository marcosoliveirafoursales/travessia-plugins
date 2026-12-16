---
name: simular-compra
description: Simula a compra de um produto do Travessia sem pagar, do clique no link ou na página até a venda aparecer no painel, e mostra onde quebrou. Use quando pedirem para simular, testar ou provar uma compra, conferir se a venda, a UTM ou o rastreio chegam, ou antes de anunciar, publicar uma página de venda ou depois de trocar preço, link ou plataforma.
---

# Simular uma compra

A simulação não cobra, não conta clique nem venda e não dispara pixel. Pode rodar quantas vezes quiser, sem pedir confirmação.

1. Descubra o produto com `listar_produtos`. Se a pessoa não disse qual, pergunte só isso.
2. Chame `simular_compra`:
   - `onde`: `link` para o link de venda, ou o nome da página (`ebook`, `travessia`) quando a dúvida é sobre ela;
   - `origem`: `anuncio`, `mensagem` (Direct) ou `direto` (sem campanha). Sem indicação, use `anuncio`, que testa tudo.
3. Antes de anunciar ou publicar, rode para o link de venda e para cada página que vende o produto.
4. Responda começando por "passou" ou "não passou". Depois, um passo por linha, com o que aconteceu.
5. Se algo falhou, diga o que significa e o próximo passo:
   - **O clique não chega ao checkout:** confira a oferta com `ver_produto` e os botões com `ver_site`.
   - **A origem se perde:** diga qual informação sumiu. O link da plataforma não deve ser divulgado; use o `linkDeVenda`.
   - **O preço é diferente:** `conferir_preco` e depois a skill `mudar-preco`.
   - **O aviso não chega ou o painel não soma:** rode mais uma vez. Se repetir, é problema do sistema: avise quem cuida do admin.
6. "Atenção" na página em prévia é normal: a venda só conta quando ela entrar no ar.
7. Termine sempre com o que a simulação não testa, que vem em `naoTestado`. Não diga que a venda está garantida: o pagamento, o pixel do checkout e o envio do aviso dependem da plataforma.
