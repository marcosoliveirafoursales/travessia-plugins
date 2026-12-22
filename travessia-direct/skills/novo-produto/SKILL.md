---
name: novo-produto
description: Cadastra um produto novo do Travessia no painel e na plataforma de venda (e-book ou outro arquivo, com capa, preço e checkout), liga às páginas que vendem, troca um produto por outro ou apaga. Use quando pedirem para criar, cadastrar, subir ou apagar um produto, vender um e-book, planilha ou guia, ou ligar um produto a uma página.
---

# Produto novo

Tudo passa pelo painel. Nunca mexa direto na plataforma de venda.

1. `listar_produtos`, para não repetir um que já existe. `ver_conexoes`: se a plataforma não estiver autorizada, diga que só a pessoa autoriza, no painel, em Conexões, e pare.
2. Junte o que falta em uma pergunta só: nome que o comprador vê, descrição, preço, garantia (7 dias ou mais), página de vendas, arquivo e capa.
3. Categoria: `categorias_da_greenn`. Sugira uma e confirme.
4. Arquivo e capa: `preparar_arquivo_da_greenn`, um envio para cada. Se não der para enviar daqui, mande o link para a pessoa enviar.
5. `criar_produto_na_greenn`. Mostre a prévia e só confirme depois do sim. O produto nasce vendendo no link do checkout.
6. Cadastre no painel o que acabou de nascer na plataforma: `definir_produto` com `plataforma: greenn`, `criar_oferta` com o preço e o `link` que vieram na resposta, e `publicar_oferta`, com confirmação. Sem isso o produto não entra em nenhuma página nem ganha link de venda.
7. Ligue às páginas com `vincular_produto`. O botão e o preço entram pela skill `mudar-pagina`. Para trocar um produto por outro em todos os botões, `trocar_produto_do_site`; depois revise e publique.
8. Termine com a skill `simular-compra` e passe o `linkDeVenda`, nunca o link da plataforma.

Página e produto novos ao mesmo tempo: crie a página primeiro (`nova-pagina`), porque o endereço dela é pedido no passo 5, e volte a ela para pôr o preço e o botão.

Se o produto já existe na plataforma, não crie outro: ache a oferta com `ofertas_da_plataforma`, cadastre com `definir_produto`, use `criar_oferta` com o link dela e `publicar_oferta`.

Para apagar, `apagar_produto`, com confirmação. Ele recusa se alguma página ou material usa o produto e diz onde. O checkout na plataforma continua vendendo até a pessoa desativar o produto lá: avise.

Curso com aulas em vídeo ainda não entra por aqui. Diga isso em vez de tentar.
