---
name: divulgar-produto
description: Entrega o link curto certo para divulgar um produto do Travessia em cada lugar (bio, story, anúncio, WhatsApp, palestra) e mostra quantos cliques e vendas cada um trouxe. Use quando pedirem link para divulgar, link curto, link com UTM, link da bio, do story, do anúncio ou do WhatsApp, criar ou apagar um link, ou saber de onde vieram as vendas.
---

# Links para divulgar

Cada lugar tem o próprio link curto. Ele leva sempre à oferta que está valendo e conta de onde a pessoa veio. Não monte endereço com UTM e não passe o link da plataforma.

1. Descubra o produto com `listar_produtos`.
2. Chame `links_de_divulgacao`. Bio, story, anúncio e WhatsApp já vêm prontos: entregue o `url` do lugar que a pessoa pediu.
3. Para outro lugar, como uma palestra ou um parceiro, confirme o nome e chame de novo com `nome`. Um link por lugar, com nome que a pessoa reconheça depois.
4. Para saber o que funcionou, compare cliques e vendas de 30 dias de cada link. Venda sem origem é de quem chegou por outro caminho: diga isso em vez de adivinhar.
5. Para apagar, `apagar_link_de_divulgacao`, com confirmação. Os quatro prontos não saem. Quem já recebeu o link apagado continua chegando ao checkout, mas o painel deixa de mostrar de onde veio.

Antes de anunciar, prove o caminho com a skill `simular-compra`.
