---
name: relatorio-do-direct
description: Monta o relatório das automações do Direct do Travessia (Instagram) para um período, com o que cresceu, o que caiu e o que está fora da meta. Use quando pedirem relatório, resumo, como estão as automações, como foi a semana ou o mês do Direct.
---

# Relatório do Direct

1. Pergunte o período só se a pessoa não disse. Padrão: últimos 7 dias. Para comparar, use também o período anterior do mesmo tamanho.
2. Chame `resumo_do_direct` com `dias` do período atual. Para a comparação, chame de novo com o dobro de dias e subtraia o período atual.
3. Para as 3 automações com mais pessoas únicas, chame `insights_da_automacao` e `ver_metas`.
4. Escreva o relatório em português, curto, nesta ordem:
   - **Resumo**: pessoas únicas, pessoas que clicaram, vendas e receita do período, com a variação em relação ao período anterior.
   - **Destaques**: até 3 automações que melhoraram, com o número que explica.
   - **Atenção**: automações abaixo da meta ou do ritmo, quedas fortes, mensagens não enviadas ou falhas. Diga o que provavelmente causa e o próximo passo.
   - **Metas**: tabela com métrica, alvo, valor atual e situação.
5. Use os nomes da tela: pessoas únicas, execuções, taxa de clique, continuaram a conversa, recuperadas pelos lembretes, contatos novos.
6. Não invente números. Se uma métrica vier vazia, diga que não há dados no período.
