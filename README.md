# Copywriter Skill para Claude

Skill de redator publicitário e institucional para o Claude. Funciona no app do Claude (web, desktop e celular) e no [Claude Code](https://code.claude.com/docs/en/skills).

Transforma o Claude em um copywriter profissional que domina frameworks clássicos de persuasão, redação institucional e comunicação de marketing, com foco em **português brasileiro (pt-BR)**.

## O que faz

- Textos de marketing e publicidade (landing pages, e-mails, anúncios)
- Redação institucional (sobre, missão, manifesto, proposta de valor)
- Chamadas e CTAs de alta conversão
- Posts para redes sociais
- Comunicados, releases e propostas comerciais
- Scripts de vídeo (VSL, institucional)
- Naming e taglines

## Frameworks incluídos

| Framework | Quando usar |
|---|---|
| **AIDA** | Landing pages, e-mails de vendas |
| **PAS** | Produtos que resolvem dor forte |
| **BAB** | Posts curtos, ads, blurbs promocionais |
| **FAB** | Páginas de produto, propostas B2B |
| **PPPP** | Alta desconfiança, B2B complexo |
| **PASTOR** | Cartas de venda longas, VSLs, webinars |
| **SLAP** | Flash sales, ofertas rápidas |

## Referências teóricas

- **Eugene Schwartz** — 5 estágios de consciência do consumidor
- **David Ogilvy** — headlines, especificidade, pesquisa
- **Gary Halbert** — escrita para uma pessoa, voz do cliente
- **Robert Cialdini** — gatilhos mentais (reciprocidade, prova social, escassez, autoridade, afinidade, coerência)
- **Checklist 4Cs** — Claro, Conciso, Convincente, Crível
- **Checklist anti-AI** — para textos que soam humanos, não robóticos

## Instalação

### No app do Claude (claude.ai, desktop e celular)

O app não lê a pasta `~/.claude/skills` do seu computador: as skills ficam na sua conta. Para adicionar esta:

1. Baixe o arquivo [`skills/copywriter/SKILL.md`](skills/copywriter/SKILL.md) deste repositório.
2. No Claude (web ou desktop), abra **Plugins** ([claude.ai/plugins](https://claude.ai/plugins)) › **Add** › **Upload plugin** e envie o arquivo. Em contas que ainda mostram **Customize**, o caminho é **Customize › Skills › Upload skill**.
3. Confira se a skill `copywriter` aparece ativada.

Em planos individuais, **Code execution and file creation** precisa estar ligado em **Settings › Capabilities**.

Para acompanhar as atualizações deste repositório, use **Plugins › Add › Add marketplace**, informe `https://github.com/durvs/copywriter-skill` e instale o plugin `copywriter`.

### No Claude Code

Como plugin (Claude Code 2.1.275 ou mais recente):

```
/plugin install copywriter --marketplace durvs/copywriter-skill
```

Em versões anteriores, são dois passos:

```
/plugin marketplace add durvs/copywriter-skill
/plugin install copywriter@durvs-copywriter
```

A skill fica disponível como `/copywriter:copywriter`.

Como skill pessoal, sem plugin:

```bash
git clone https://github.com/durvs/copywriter-skill.git
mkdir -p ~/.claude/skills
cp -r copywriter-skill/skills/copywriter ~/.claude/skills/
```

A skill fica disponível como `/copywriter`.

> **Atenção:** clonar o repositório direto em `~/.claude/skills/copywriter` não funciona mais. O Claude Code procura o arquivo em `~/.claude/skills/copywriter/SKILL.md`, e neste repositório ele fica em `skills/copywriter/SKILL.md`.

## Uso

Descreva a tarefa e o Claude aplica a skill sozinho, ou chame pelo nome:

```
/copywriter Escreva o hero de uma landing page para um SaaS de automação de atendimento.
O público são pequenas e médias empresas. Tom profissional mas acessível.
```

A skill vai:

1. Diagnosticar público-alvo e estágio de consciência
2. Escolher o framework mais adequado
3. Redigir o copy
4. Aplicar o checklist de revisão (4Cs + anti-AI)
5. Entregar variações de headlines e CTAs

## Estrutura do repositório

```
copywriter-skill/
├── .claude-plugin/
│   ├── plugin.json        # manifesto do plugin
│   └── marketplace.json   # catálogo para instalar direto do GitHub
├── skills/
│   └── copywriter/
│       └── SKILL.md       # a skill
└── README.md
```

## Manutenção

Ao publicar uma mudança, aumente `version` em `.claude-plugin/plugin.json` e `metadata.version` no `SKILL.md`. Quem instalou pelo marketplace no Claude Code só recebe a atualização quando a versão muda.

O frontmatter do `SKILL.md` aceita apenas `name`, `description`, `license`, `allowed-tools`, `metadata` e `compatibility`. Qualquer outra chave faz o upload no app do Claude falhar.

Para validar antes de publicar:

```bash
claude plugin validate .
```

## Licença

MIT
