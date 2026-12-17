---
name: mudar-pagina
description: Muda uma página dos sites do Travessia (home, e-book, workshop ou outra em momentotravessia.com.br), gera a prévia com link próprio, revisa e publica só com aprovação. Use quando pedirem para trocar texto, foto, vídeo, seção, botão ou qualquer coisa em uma página do site.
---

# Mudar uma página do site

Quem pede não é da área técnica. Fale em português simples e mostre, em vez de explicar.

1. Chame `guia_dos_sites` e `listar_sites`. Se o site já tem prévia aberta por outra pessoa, avise quem mexeu e o que mudou (`versoes_do_site`) antes de somar a sua mudança.
2. Chame `ler_arquivo` e localize o trecho. Se o pedido tiver duas leituras, pergunte uma vez, com opções.
3. Mude com `trocar_trechos_site`, só o que foi pedido. Em `mudanca`, escreva uma frase que qualquer pessoa entenda.
4. Preço, oferta ou link de compra não são mudados na página: use a skill `mudar-preco`. Foto ou vídeo novo: skill `usar-midia`.
5. Chame `revisar_pagina`. Corrija os problemas e revise de novo, até aprovar. Avisos: conte os que importam.
6. Mostre a imagem do celular primeiro, depois a do computador, e o link da prévia. Diga em uma ou duas frases o que mudou e pergunte se pode publicar.
7. Com o sim da pessoa, chame `publicar_site`, confirme com o código e mande o endereço final. Se ela pedir ajuste, volte ao passo 3.

Nunca publique sem um sim claro para aquela versão. Se a pessoa não tiver permissão de publicar, mande o link da prévia para ela passar à Denise.

## Outros pedidos

- **Arquivo que não é foto nem vídeo** (PDF, fonte, imagem pronta): `preparar_arquivo_do_site`. Para tirar um arquivo, `apagar_arquivo_do_site`.
- **Desistir da prévia:** `descartar_previa_site`, com confirmação. O que está no ar não muda.
- **Nome do site ou pixel da Meta:** `ajustar_site`, com confirmação.
- **Apagar uma página:** precisa estar fora do ar (`despublicar_site`) e depois `apagar_site`, com confirmação. Não tem volta: diga isso antes.
