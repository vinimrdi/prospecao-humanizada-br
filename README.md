# prospecao-humanizada-br

**Agent skill de prospecção B2B humanizada no Brasil.**

Transforma dados públicos (CNPJ da Receita Federal + site/Google) em **reuniões comerciais**, com qualidade sobre volume, aquecimento social extremo, mensagens únicas, **aprovação humana por padrão** e guardas LGPD / Meta / LinkedIn / e-mail.

Genérica para qualquer nicho. Sem cliente ou marca embutidos.

## Princípio

Poucos contatos por dia, cada um pesquisado, cada mensagem única.  
Na dúvida entre acelerar e proteger a conta → **proteger a conta**.

## Install

```bash
git clone https://github.com/vinimrdi/prospecao-humanizada-br ~/.claude/skills/prospecao-humanizada-br
```

`SKILL.md` deve ficar na raiz da skill.

## Uso

1. Preencher `assets/modelo-config-alvo.md` (obrigatório).
2. Pedir ao agente: descoberta CNPJ → enriquecimento → ranking A/B/C.
3. Aquecer perfil e leads no ritmo de `references/limites-seguros.md`.
4. Aprovar fila diária de mensagens.
5. Classificar respostas e marcar reuniões.

## Layout

```
prospecao-humanizada-br/
  SKILL.md
  README.md
  references/
    descoberta-receita.md
    enriquecimento.md
    ranking.md
    aquecimento-social.md
    limites-seguros.md
    mensagens.md
    email.md
    respostas.md
    metricas.md
    guardas-legais.md
  assets/
    modelo-config-alvo.md
    modelo-diario.md
    modelo-fila-aprovacao.md
    modelo-relatorio.md
```

## Limites

Teto **configurável** no alvo, com **hard max** de segurança (ex.: seguir IG ≤ 5/dia, default 1). Ver `references/limites-seguros.md`.

## Aviso

Não é assessoria jurídica nem garantia contra banimento. Opera no conservador. Revise antes de uso em cliente.

## Versão

**1.0.0** — Fluxo 12 etapas, CNPJ BR, ranking, aquecimento, gate pré-envio, aprovação humana, funil até reunião.
