---
name: revisar-metas
description: Revisa as metas das automações do Direct do Travessia, mostra o que está fora do ritmo e cria ou ajusta metas. Use quando falarem de metas, objetivos, alvo do mês ou se a automação vai bater o número.
---

# Revisar e definir metas

1. Se a pessoa não disse a automação, chame `listar_automacoes` com `status: ativa` e pergunte qual, ou faça para todas as ativas.
2. Chame `ver_metas`. Para cada meta mostre: métrica, alvo, valor atual, progresso, projeção (quando houver) e situação (atingida, no ritmo, abaixo).
3. Para metas abaixo, chame `insights_da_automacao` e explique em uma frase o que está segurando o número (ex.: poucas pessoas continuam depois das boas-vindas, taxa de clique baixa).
4. Para criar ou mudar uma meta, use `definir_meta` com `metrica`, `alvo`, `periodo` (`mes`, `semana` ou `sempre`) e, se for de uma jornada só, `jornada`. Taxas são de 0 a 100.
5. Para sugerir um alvo, parta do valor atual e da projeção do período; não proponha mais que 30% acima da projeção sem a pessoa pedir.
6. Para remover, confirme com a pessoa e use `remover_meta`.
