---
name: nova-automacao
description: Cria uma automação nova do Direct do Travessia em rascunho, a partir de um post ou reel, das palavras que disparam e da mensagem que a pessoa deve receber. Use quando pedirem para criar, montar ou preparar uma automação, um comentário vira DM ou uma resposta automática no Instagram.
---

# Nova automação em rascunho

A automação sempre nasce em rascunho. Nunca ative nesta skill: ativar é com a skill `acao-no-ar`.

1. Entenda o objetivo: em qual post (ou qualquer post, ou o próximo), quais palavras disparam, o que a pessoa recebe no direct e qual link (se houver).
2. Se faltar o post, chame `listar_posts` e mostre os mais recentes para a pessoa escolher.
3. Chame `listar_modelos` e escolha o modelo que bate com o gatilho (comentário num post específico, em qualquer post, no próximo reel, palavra no direct, story...).
4. Chame `criar_rascunho` com o modelo e um nome claro.
5. Chame `ver_automacao` para ver o formato e use `editar_automacao` para preencher, em uma ou poucas chamadas:
   - `gatilho`: `incluir` (palavras), `alvo` e `posts`, `alvoEscolhido: true`, `modoEscolhido: true`;
   - `respostaPublica`: só se a pessoa quiser responder no post; para frases, use `gerar_frases` e mostre antes;
   - jornada `a`: boas-vindas com botão quando o gatilho for comentário (a Meta só libera a segunda mensagem depois que a pessoa responde) e os blocos da sequência.
6. Depois de cada edição, leia `pendenciasParaAtivar` e resolva o que for possível. O que depender de decisão da pessoa, pergunte.
7. Termine dizendo o nome da automação, o que ela faz em uma frase e o que ainda falta. Lembre que ela está em rascunho e pode ser revisada no admin.

Textos de exemplo devem ser genéricos. Não use emoji a menos que a pessoa peça.

Se a nova é parecida com uma que já existe, comece por `duplicar_automacao` e mude só o que é diferente.
