---
name: mudar-preco
description: Muda a oferta de um produto do Travessia na página e no checkout juntos - preço, preço cheio, formas de pagamento, parcelas, juros, cupom ou uma promoção com data para começar e acabar - e mostra como estão a oferta e as vendas. Use quando falarem de preço, promoção, desconto, oferta, cupom, parcelas, Pix, boleto, PayPal, checkout, Black Friday, link antigo, quantas vendas teve, desfazer uma mudança de preço, abrir ou fechar vendas e lista de espera.
---

# Preço e oferta

O preço mora no cadastro e todas as páginas leem de lá. Nunca escreva preço na página e nunca mexa direto na plataforma de venda: tudo passa pelo admin.

## Mudar um produto que já está à venda

1. Descubra o produto com `listar_produtos`. Chame `ver_oferta_atual` e diga como está hoje: preço, preço cheio, formas de pagamento, parcelas, quem paga os juros e cupom.
2. Se `podeEditar` vier falso, explique o `motivo` e pare.
3. Chame `editar_oferta` só com o que muda. Regras que mudam a resposta:
   - `formas` é a lista completa que passa a valer, não só a que entrou ou saiu. Parta da lista de hoje.
   - promoção leva `inicio` e `fim`, com `-03:00`. Quando acaba, o preço atual volta sozinho.
   - sem prazo, não mande datas: vale na hora.
   - não calcule parcela: o valor vem na prévia.
4. Mostre a prévia em tabela, hoje e depois, e diga o que acontece no checkout, nas páginas e no link antigo. Só confirme, com o código, depois do sim da pessoa.
5. Leia a resposta:
   - `emRevisao`: a plataforma ainda está liberando a oferta nova. O preço de hoje continua e a troca acontece sozinha, em geral em menos de um minuto. Espere um pouco e chame `ver_oferta_atual`. Não edite de novo nesse meio tempo.
   - `linkAntigoPendente`: o link antigo da plataforma continua vendendo pelo preço de antes. Passe os passos de `proximoPasso` para a pessoa: só ela consegue encerrar. Quando disser que encerrou, chame `conferir_link_antigo`. Se ela preferir deixar vendendo, chame com `manter`.
   - recusa dizendo que a plataforma não aceitou mudar a oferta: pergunte se pode criar uma oferta nova e repita com `criarNova`.
6. Termine com `simular_compra` para provar que o link de venda funciona.

Se a pessoa quiser deixar o link antigo vendendo, use `linkAntigo: manter`. O padrão é descontinuar.

Para voltar atrás, `desfazer_edicao_da_oferta`: volta só a última edição e também pede confirmação.

## Outros pedidos

- **Vendas:** `vendas_do_produto` lê as vendas pagas dos últimos 90 dias, por dia e por oferta. Venda nova entra sozinha no painel, mesmo sem aviso da plataforma. `foraDoPainel` mostra ofertas antigas que ainda vendem: conte para a pessoa.
- **Primeira oferta de um produto:** `criar_oferta`, mostrar o resumo e `publicar_oferta`, com confirmação.
- **Fechar vendas ou abrir lista de espera:** `definir_produto` com `vendas` e `linkDaEspera`. Vale na hora e pede confirmação. O link direto da plataforma continua vendendo: avise.
- **Trocar a imagem do produto:** `preparar_arquivo_da_greenn` com finalidade `capa`, enviar a imagem e depois `trocar_imagem_do_produto`, com confirmação. Muda no painel e no checkout.
- **Nome ou garantia que o comprador vê ao pagar:** `mudar_produto_no_checkout`, com confirmação. O nome das páginas é outro e muda em `definir_produto`.
- **Encerrar uma oferta:** `encerrar_oferta`. O produto nunca fica sem preço: se ela for a única, a recusa traz as candidatas. Pergunte à pessoa quem entra no lugar, sem escolher por ela, e chame de novo com `quemAssume` ou com `por`, que cria uma oferta nova. Para parar de vender de vez, feche as vendas com `definir_produto`.
- **Apagar uma oferta em rascunho ou encerrada:** `apagar_oferta`, com confirmação. Oferta publicada precisa de `encerrar_oferta` antes.
- **Divulgar:** use a skill `divulgar-produto`. Nunca passe o link da plataforma.

Datas sempre no fuso de Brasília. "Até dia 31" quer dizer `2026-12-31T23:59:00-03:00`; confirme a hora com a pessoa.

Contagem regressiva só com prazo de verdade. Nada de urgência falsa.
