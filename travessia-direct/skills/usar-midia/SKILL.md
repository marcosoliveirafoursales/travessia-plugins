---
name: usar-midia
description: Coloca fotos e vídeos na biblioteca do site do Travessia e nas páginas, já no tamanho certo para celular e computador. Use quando mandarem uma foto ou vídeo para o site, pedirem para trocar uma imagem ou perguntarem que fotos existem.
---

# Fotos e vídeos

1. Pergunte, se ainda não souber: a imagem é nossa, ou quem aparece autorizou o uso? Sem esse sim, não envie.
2. Olhe a imagem e escreva o `alt`: o que aparece, em uma frase, sem "imagem de".
3. `preparar_envio_de_midia` com um nome que descreva (`denise-palco-sp`), não `foto1`.
4. Se o arquivo está na conversa e dá para rodar comandos, envie com o `comando`. Se o envio falhar ou não houver como, mande o `linkParaAPessoa`: ela abre no celular, escolhe o arquivo e pronto.
5. `concluir_midia`. Vídeo leva 1 ou 2 minutos; confira com `ver_midia`.
6. Para usar na página, siga a skill `mudar-pagina`. Foto em `<img src="midia:nome">`, vídeo em `<video data-midia="nome" controls>`.

Na prévia, confira se o rosto não foi cortado no celular. Foto muito rosada foge da paleta: avise e sugira outra.

Se a biblioteca está vazia ou falta uma imagem que já aparece no site, `trazer_imagens_das_paginas` copia as que as páginas usam. Repita até `faltam` zerar.

Para trocar uma foto em todas as páginas de uma vez, envie a nova e chame `trocar_imagem_nas_paginas`. Ela entra recortada no mesmo formato da antiga: mostre as prévias e confira os rostos antes de publicar.

Para corrigir o texto que descreve a imagem, `ajustar_midia`. Para apagar, `apagar_midia`, com confirmação: só funciona se nenhuma página usa o arquivo.
