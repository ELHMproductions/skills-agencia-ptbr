# Skills para Agências (PT-BR)

Kit gratuito de **skills do Claude** para quem produz conteúdo para redes sociais em português: agências, social medias, freelancers e pequenas empresas.

Cada skill ensina o Claude a fazer uma tarefa do dia a dia de agência do jeito certo, com estrutura testada e na voz da marca.

Criado e mantido pela **ELHM Productions** — Belo Horizonte, MG.

---

## O que vem no kit

| Skill | O que faz |
|---|---|
| [`briefing-cliente`](skills/briefing-cliente/SKILL.md) | Conduz o briefing de um cliente novo e gera o arquivo `marca.md` |
| [`carrossel`](skills/carrossel/SKILL.md) | Carrosséis slide a slide, com gancho, conteúdo e chamada para ação |
| [`roteiro-reels`](skills/roteiro-reels/SKILL.md) | Roteiros de Reels, TikTok e Shorts com cenas, falas e texto na tela |
| [`legenda`](skills/legenda/SKILL.md) | Legendas por plataforma, com primeira linha forte e hashtags enxutas |
| [`calendario-conteudo`](skills/calendario-conteudo/SKILL.md) | Calendário semanal ou mensal com pilares, formatos e objetivos |

## Como funciona

1. Rode a skill **`briefing-cliente`** com o cliente novo. Ela gera o arquivo `marca.md`.
2. Coloque o `marca.md` na pasta do projeto daquele cliente.
3. Peça o que precisar: "faz um carrossel sobre X", "roteiro de Reels sobre Y". As outras skills leem o `marca.md` e escrevem na voz da marca.

Veja um exemplo completo em [`exemplos/marca.md`](exemplos/marca.md), com uma marca fictícia.

## Instalação

### Claude Code

Copie a pasta da skill para a sua pasta de skills:

```bash
git clone https://github.com/ELHMproductions/skills-agencia-ptbr.git
cp -r skills-agencia-ptbr/skills/* ~/.claude/skills/
```

Para usar só em um projeto, copie para `.claude/skills/` dentro da pasta do projeto.

### Claude (app e site)

1. Compacte a pasta da skill desejada (por exemplo, `carrossel/`) em um arquivo `.zip`.
2. No Claude, vá em **Configurações > Capacidades > Skills** e envie o arquivo.

> Os nomes de menus podem mudar. Se não encontrar, procure "Skills" nas configurações.

## Boas práticas

- **Nunca publique o `marca.md` de um cliente real** em repositório público. Ele tem informações estratégicas do cliente.
- As skills não inventam dados. Quando falta um número, elas marcam `[DADO A CONFIRMAR]` para você checar.
- Revise sempre antes de publicar. A skill acelera, quem aprova é você.

## Contribua

Achou um jeito melhor de fazer? Quer uma skill nova? Veja o [guia de contribuição](CONTRIBUTING.md).

Ideias para as próximas versões:

- [ ] Stories em sequência
- [ ] Roteiro de anúncio para Meta Ads
- [ ] Resposta a comentários e direct
- [ ] Relatório mensal para cliente

## Licença

[MIT](LICENSE) — use, adapte e distribua à vontade, inclusive em trabalhos comerciais. Só mantenha o aviso de licença.
