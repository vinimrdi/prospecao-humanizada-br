# Limites seguros (configuráveis + trava máxima)

O dono **pode** subir o ritmo no config, mas o agente **recusa** valores acima do teto de segurança da skill. Objetivo: uso realista sem incentivar banimento.

## Tetos de segurança (hard max — não ultrapassar)

| Ação | Hard max | Nota |
|------|----------|------|
| Seguir novos no Instagram / dia | **5** | Começar em 1; só subir após semanas limpas |
| Curtidas em perfis-alvo / dia | **8** | Máx. 1–2 por perfil visitado |
| DMs Instagram novos / dia | **3** | Só após aquecimento prévio daquele perfil |
| Convites LinkedIn / semana | **15** | Preferir ≤ 10; nota personalizada sempre |
| Mensagens LinkedIn novos threads / dia | **5** | |
| E-mails frios / dia (domínio aquecido) | **20** | Contas novas: começar em 5 |
| WhatsApp/telefone primeiras abordagens / dia | **5** | Só número comercial público + contexto |

Qualquer pedido acima disso → agente mantém o hard max e explica o risco.

## Defaults recomendados (início)

| Ação | Default |
|------|--------|
| Seguir IG / dia | **1** |
| DM IG / dia | **0–1** (só depois de dias de sinal) |
| Convites LinkedIn / semana | **5** |
| E-mails / dia | **5** (domínio separado e aquecido) |

## Escalada de ritmo

Só aumentar um degrau se **simultaneamente**:

1. ≥ 14 dias sem aviso/captcha/restrição
2. Dono aprovou por escrito no config (`limites.*`)
3. Taxa de opt-out e reclamação continua baixa

Se houver qualquer sinal de plataforma → voltar ao default mínimo e pausa ≥ 7 dias.

## Horários

- Horário comercial plausível do **destinatário** (fuso BR)
- Variar minutos; evitar padrões redondos repetidos (sempre :00)
- Sem madrugada, sem rajadas de ações em poucos minutos
