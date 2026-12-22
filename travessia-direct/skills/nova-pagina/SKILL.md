---
name: nova-pagina
description: Cria uma página nova no Travessia em um endereço próprio, como aula-gratis.momentotravessia.com.br, com o visual da marca, prévia, revisão e publicação. Use quando pedirem página nova, landing page, página de captura, página de vendas, página de evento ou um domínio novo.
---

# Página nova

1. Entenda com a pessoa, perguntando só o que faltar: para quem é, o que a página precisa conseguir (vender, inscrever, informar), qual produto do cadastro e qual endereço (curto, sem acento).
2. Chame `guia_dos_sites`, `listar_sites`, `listar_produtos` e `listar_midias`.
3. Proponha o esqueleto em texto: título principal, seções e botão. Espere o ok.
4. Se a página vende um produto que não existe na lista, use a skill `novo-produto`. Se ele já está à venda na plataforma, cadastre com `definir_produto`, monte a oferta com `criar_oferta` e publique com `publicar_oferta`.
5. `criar_site` com título e descrição pensados para o Google. Para uma página parecida com outra, use `copiarDe`.
6. Escreva a página com os blocos do kit e `trocar_trechos_site` ou `salvar_arquivo`. Primeira tela no celular: promessa, preço (se houver) e botão. Um pedido por página.
7. Para página de produto, inclua os dados para o Google com preço por `{{oferta:...}}`.
8. `revisar_pagina` até aprovar. Mostre celular, computador e link da prévia.
9. Com o sim da pessoa, `publicar_site`. O endereço já fica no ar, com rastreio.

Página que já existe pronta em arquivos (feita em outro lugar): junte tudo em um zip com o `index.html`, use `preparar_pacote_do_site` e `abrir_pacote_do_site`, e siga do passo 8. Se o endereço principal ainda abre uma página antiga, `conferir_endereco_do_site` diz quando a troca já valeu.

Não prometa resultado, emprego ou prazo, e não invente depoimento, número ou fala da Denise.
