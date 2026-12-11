---
name: campanha-do-material
description: Liga um material gratuito do Travessia a uma campanha (automação do Direct, como "comente ROTA e receba o manual") e acompanha visitas, cliques e vendas do material. Use quando pedirem para divulgar um material, criar a automação de entrega ou ver como um material está performando.
---

# Campanha do material

A UTM da campanha segue do link da automação até o checkout: quem chega pelo Direct e compra aparece no Insights da automação. Quem chega sem UTM (bio, compartilhado) aparece nos números do material.

1. Chame `listar_materiais`. A página precisa estar no ar; se estiver em rascunho, mande o link da prévia e ofereça publicar.
2. Para entregar pelo Direct, use a skill `nova-automacao` com o link do material (`url` do material) como destino do botão. Sugira uma palavra curta igual ao nome do material (ex.: ROTA) e uma boas-vindas que diga o que a pessoa vai receber.
3. Para acompanhar:
   - `numeros_do_material` (7, 30 ou 90 dias): visitas, pessoas, cliques por botão e origem;
   - `insights_da_automacao` da automação que entrega o material: pessoas, cliques e vendas da campanha.
4. Leia junto: se muitas pessoas recebem e poucas abrem, o problema está na DM; se abrem e não clicam, está no material (use `revisar-material`); se clicam e não compram, está na página de venda ou no preço.
5. Termine com 3 números principais e uma recomendação.
