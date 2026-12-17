---
name: revisar-material
description: Revisa um material (página de manual gratuito) do Travessia com olhar de marketing e conversão, e aplica as correções no rascunho. Use quando pedirem para revisar, melhorar, deixar mais vendedor ou checar um material antes de publicar.
---

# Revisão de marketing do material

1. Chame `guia_das_paginas` e `ver_material`. Se a página já está no ar, chame também `numeros_do_material` (30 dias).
2. Confira e liste o que encontrar, em ordem de impacto:
   - **Problemas e avisos** que vieram em `ver_material`.
   - **Um objetivo**: existe um próximo passo principal (geralmente o e-book barato) e ele aparece pelo menos 3 vezes (abertura, meio, oferta)?
   - **Botão que diz o que entrega**: nada de "clique aqui" ou "saiba mais" sozinho.
   - **Produto certo no lugar certo**: a chamada de cada capítulo fala da dor daquele capítulo.
   - **Preço ancorado**: a oferta mostra o que o produto tem e o material não tem, e o preço.
   - **Escada**: o material atual marcado como "você está aqui" e o próximo passo logo abaixo.
   - **Prova**: números com fonte; nenhuma promessa de resultado, emprego ou prazo.
   - **Leitura no celular**: parágrafos de até 4 linhas, listas no lugar de blocos longos, títulos com uma parte em itálico.
   - **Links**: nenhum produto provisório.
   - **Números** (se no ar): botões com muito clique e pouca venda, botões sem clique, origem das visitas.
3. Mostre a lista com a sugestão de texto de cada correção. Aplique as aprovadas com `trocar_trechos` (ou `salvar_pagina` para mudanças grandes). Não mude o `data-botao` de botões que já estão no ar.
4. Mande o link da prévia e diga o que mudou. Publicar só com a confirmação da pessoa.

Para ver quem mudou o quê, `versoes_do_material`; para voltar a uma versão, `restaurar_versao`. Para tirar do ar, `despublicar_material`, com confirmação.
