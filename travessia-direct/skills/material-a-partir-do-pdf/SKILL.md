---
name: material-a-partir-do-pdf
description: Transforma um manual em PDF do Projeto Travessia (ROTA, Travessia, Horizonte, Mães e Pais ou outro) numa página de Materiais com o mesmo layout e botões que levam direto a cada produto. Use quando anexarem um PDF e pedirem para virar página, material, landing ou link rastreado.
---

# Material a partir do PDF

A página nasce em rascunho, com um link de prévia. Publicar é só no fim, com a confirmação da pessoa.

1. Chame `guia_das_paginas` e siga tudo o que está nele: componentes da marca, regras dos botões e marketing.
2. Leia o PDF inteiro. Anote, página por página: rótulo pequeno em maiúsculas, título (e a parte em itálico), textos, checklists, números com fonte, tabelas, avisos, chamadas para produto e o texto de cada botão.
3. Chame `listar_produtos`. Para cada botão do PDF, escolha o produto pelo que o texto vende (e-book, comunidade, consultoria, programa gravado, mapeamento, Instagram). Os links dos PDFs vão todos para a página de links: ignore-os e use `href="produto:<id>"`. Se faltar um produto, cadastre com `definir_produto` e `provisorio: true`, apontando para `https://links.momentotravessia.com.br/` até a pessoa passar o link certo.
4. Escreva o HTML da página seguindo a ordem do PDF e os componentes do guia: capa, abertura, cenário em números, capítulos com checklists e uma chamada no fim, erros comuns, oferta, escada, cartões, fechamento, fontes e rodapé. Dê a cada botão um `data-botao` curto e legível (`c3-ebook`, `oferta-ebook`, `fim-projeto`) e a cada caixa de marcar um `data-marcar` único.
5. Troque botões genéricos ("Clique aqui", "Para saber mais") por chamadas que digam o que a pessoa ganha.
6. `salvar_pagina` com um endereço curto (`horizonte`, `maes-e-pais`), `titulo` (aba do navegador), `descricao` (uma frase para o compartilhamento no WhatsApp) e o `html`. Corrija todos os `problemas` e os avisos que fizerem sentido; para ajustes pequenos use `trocar_trechos`.
7. Termine com: o link da prévia (para abrir no celular), quantos botões, quais produtos estão com link provisório e o que você mudou em relação ao PDF. Pergunte se pode publicar. Para publicar, use `publicar_material`, sempre mostrando o resumo antes.

Mantenha o texto da Denise como está no PDF. Não invente números, fontes ou promessas.
