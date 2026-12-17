# Plugins do Travessia

Marketplace de plugins do Projeto Travessia para o Claude.

## Direct do Travessia

Servidor MCP do admin (`https://api-admin.momentotravessia.com.br/mcp`) e 19 skills para operar o Direct, os Sites e os Materiais.
O acesso exige login no admin do Travessia e estar em um dos grupos `mcp-leitura`, `mcp-edicao`, `mcp-publicacao`
ou `admin`.

### Claude Code

```
/plugin marketplace add marcosoliveirafoursales/travessia-plugins
/plugin install travessia-direct@travessia
```

No primeiro uso, `/mcp` → `travessia-direct` → Authenticate abre o login do admin.

Para atualizar: `/plugin marketplace update travessia`.

### App do Claude (claude.ai, desktop)

1. Customize → Connectors → Add custom connector
   - URL: `https://api-admin.momentotravessia.com.br/mcp`
   - Advanced settings → OAuth Client ID: `1kvp7en6kl2u1050c7l5rlplh` (sem secret)
2. Connect e entre com o login do admin.
3. Customize → Plugins → adicionar o marketplace `marcosoliveirafoursales/travessia-plugins` e instalar
   `travessia-direct`. Se a opção não aparecer, baixe o zip da última versão em Releases e faça o upload em
   Customize → Skills.

## Skills

| Skill | Para |
|---|---|
| `relatorio-do-direct` | relatório do período com destaques, quedas e metas |
| `nova-automacao` | montar uma automação em rascunho a partir de um post |
| `revisar-metas` | ver o que está fora do ritmo e criar ou ajustar metas |
| `investigar-dm` | descobrir por que alguém não recebeu a DM |
| `acao-no-ar` | ativar, pausar, mudar o que está no ar, responder e enviar, com prévia e confirmação |
| `material-a-partir-do-pdf` | transformar um manual em PDF numa página de Materiais |
| `novo-material` | criar um material gratuito do zero |
| `revisar-material` | revisão de marketing do material, com correções no rascunho |
| `campanha-do-material` | ligar o material a uma automação e acompanhar os números |
| `mudar-pagina` | mudar uma página do site, com prévia em link próprio e aprovação |
| `nova-pagina` | criar uma página nova em um endereço próprio |
| `novo-produto` | cadastrar, vender, ligar às páginas ou apagar um produto |
| `mudar-preco` | preço, parcelas, promoção com data e link de compra |
| `divulgar-produto` | link curto de cada lugar, com cliques e vendas |
| `simular-compra` | provar o caminho de uma compra sem pagar, do link até o painel |
| `usar-midia` | levar fotos e vídeos para a biblioteca e para as páginas |
| `mudar-kit` | cores, blocos e regras da marca em todas as páginas |
| `revisar-pagina` | conferir celular, Google, contraste, rastreio e oferta |
| `historico-da-pagina` | quem mudou o quê e como voltar atrás |

## Publicar uma atualização

1. Edite as skills em `travessia-direct/skills/`.
2. Suba a versão em `travessia-direct/.claude-plugin/plugin.json` e em `.claude-plugin/marketplace.json`.
3. Commit e push em `main`.
