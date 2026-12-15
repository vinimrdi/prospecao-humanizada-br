---
name: prospecao-humanizada-br
description: >
  Prospecção B2B humanizada no Brasil: transforma dados públicos (CNPJ Receita
  Federal + site/Google) em reuniões comerciais com qualidade sobre volume,
  aquecimento social extremo, mensagens únicas, aprovação humana por padrão e
  guardas LGPD/Meta/LinkedIn/e-mail. Use quando o dono quiser prospectar empresas
  brasileiras, montar lista por CNAE/cidade, ranquear leads, aquecer Instagram ou
  LinkedIn sem banimento, redigir DMs/e-mails personalizados, classificar respostas
  ou medir funil até reunião. Triggers: prospecção B2B Brasil, prospecção humanizada,
  CNPJ dados abertos, cold outreach BR, aquecimento Instagram, convite LinkedIn,
  lista de empresas CNAE, fila de aprovação, LGPD prospecção. Nunca inventar contato,
  nunca enviar sem aprovação (salvo modo automático explícito), nunca contornar
  limite de plataforma.
metadata:
  author: vinimrdi
  version: "1.0.0"
  language: pt-BR
  market: BR
  tags: [prospeccao, b2b, brasil, cnpj, lgpd, linkedin, instagram, email, humanizada, agent-skills]
---

# Prospecção Humanizada BR

Sistema de prospecção B2B para o **mercado brasileiro**, genérico para qualquer
nícho e empresa. O agente (Muse / Claude / similar) opera **no perfil e sob a
conta do dono**, com comportamento humano exageradamente cuidadoso.

**Objetivo:** dados públicos → empresas ranqueadas → abordagem cautelosa →
reuniões comerciais, **sem** spam, **sem** restrição de conta e **sem** queimar marca.

**Princípio central:** qualidade sobre volume. Poucos contatos por dia, cada um
pesquisado, cada mensagem única. Na dúvida entre acelerar e proteger a conta,
**proteger a conta**.

## Quando ativar

- Montar ou atualizar alvo de prospecção (ICP Brasil)
- Descobrir empresas via base CNPJ (Receita Federal)
- Enriquecer e ranquear leads (faixas A/B/C)
- Preparar e executar aquecimento social (Instagram / LinkedIn)
- Redigir mensagens únicas e fila de aprovação
- Classificar respostas e avançar para reunião
- Relatório diário / semanal de funil

## Quando NÃO usar

- Disparo em massa, compra de lista ou scraping agressivo de redes
- Contornar captcha, aviso ou limite de plataforma
- Inventar e-mail, telefone ou perfil
- Prospectar pessoa física com dado sensível sem base legal

## Travas absolutas

1. **Sem `config/alvo.yaml` (ou equivalente) completo, a skill não roda.**
2. **Nada é enviado sem aprovação humana**, salvo modo automático **ligado por escrito** pelo dono, com limites numéricos no config.
3. **Nunca inventar** contato, cargo, post ou sinal de compra.
4. **Nunca** seguir/deixar de seguir para inflar métrica; **nunca** comentário genérico em massa.
5. **Aviso, captcha ou restrição da plataforma → parar tudo ≥ 7 dias** e avisar o dono.
6. **Opt-out / "não contate" → exclusão imediata e permanente** em todos os canais.
7. Dado público ≠ dado livre: registrar **base legal, finalidade e canal de oposição** (LGPD).
8. Teto diário/semanal é **configurável**, mas não pode ultrapassar o **teto de segurança** da skill (ver `references/limites-seguros.md`).
9. Um canal por empresa por vez, com intervalo de dias entre canais.
10. Scripts só baixam/filtram/deduplicam — **nunca enviam** mensagem sozinhos.

## Fluxo (12 etapas)

1. **Alvo** — gravar ICP e regras em config (`assets/modelo-config-alvo.md`).
2. **Receita Federal** — baixar **todas** as partes relevantes da base CNPJ; filtrar; deduplicar por CNPJ (`references/descoberta-receita.md`).
3. **Enriquecimento** — Google + site oficial apenas; marcar contato confirmado / provável / não encontrado (`references/enriquecimento.md`).
4. **Ranking 0–100** — faixas A/B/C; só A em abordagem ativa; frase explicativa por empresa (`references/ranking.md`).
5. **Perfil que prospecta** — completo, aquecido, sem restrição (`references/aquecimento-social.md`).
6. **Aquecimento humanizado** — limites baixos, horários irregulares, pausas longas, diário de ações.
7. **Mensagens únicas** — fato verificável da empresa; checagem pré-envio (`references/mensagens.md`).
8. **Canais em ordem** — social aquecido → e-mail confirmado → telefone/WhatsApp comercial público (`references/email.md`).
9. **Aprovação humana** — fila diária aprovar / editar / descartar (`assets/modelo-fila-aprovacao.md`).
10. **Respostas → reunião** — classificar; interessado = prioridade; max 2 follow-ups sem resposta (`references/respostas.md`).
11. **Métricas** — diário curto + semanal de funil (`references/metricas.md`).
12. **Guardas** — LGPD, Meta, LinkedIn, e-mail, marca (`references/guardas-legais.md`).

## Conceitos incorporados (sem copiar código de terceiros)

Inspiração de práticas de mercado (Sellbird-like, qualificação B2B, agentes de vendas):

- Aprovação por padrão + kill switch mental (parar tudo se risco)
- Gate pré-envio determinístico (personalização, sem link na 1ª, sem promessa vazia)
- Sinais de compra no site da própria empresa
- Status de contato: confirmado / provável / inválido
- Stop-on-opt-out imediato; não insistir após pedido de saída
- Funil encontrado → A → abordado → resposta → reunião
- Qualificação leve tipo BANT **só como sinais públicos no ranking** (não interrogatório frio)
- Domínio de envio separado e volume baixo para e-mail

## Modos de operação

| Modo | Comportamento |
|------|----------------|
| **Padrão (recomendado)** | Agente pesquisa, ranqueia, redige, agenda ações de aquecimento sugeridas; **dono aprova cada envio** |
| **Assistido** | Agente sugere o plano do dia; dono executa cliques nas redes; agente só redige e registra |
| **Automático** | Só se `modo_envio: automatico` no config **e** limites ≤ teto de segurança; ainda assim respeita opt-out e parada por aviso de plataforma |

## Saídas esperadas

- Lista ranqueada (A/B/C) com nota e frase-motivo
- Fila de aprovação do dia
- Diário de prospecção (ações + timestamps)
- Relatório diário e semanal
- Rascunhos de resposta classificados

## Progressive disclosure

- `references/descoberta-receita.md`
- `references/enriquecimento.md`
- `references/ranking.md`
- `references/aquecimento-social.md`
- `references/limites-seguros.md`
- `references/mensagens.md`
- `references/email.md`
- `references/respostas.md`
- `references/metricas.md`
- `references/guardas-legais.md`
- `assets/modelo-config-alvo.md`
- `assets/modelo-diario.md`
- `assets/modelo-fila-aprovacao.md`
- `assets/modelo-relatorio.md`

## Critério de pronto (dono não técnico)

Configurou o alvo → recebeu lista A → aprova abordagens uma a uma → vê aquecimento em ritmo humano → respostas classificadas → funil até reunião → **zero** aviso de plataforma e **zero** mensagem idêntica a outra.
