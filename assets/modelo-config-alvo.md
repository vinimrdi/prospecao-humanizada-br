# Config do alvo (preencher antes de rodar)

```yaml
# prospecao-humanizada-br — config genérico
versao: 1

oferta:
  o_que_vende: ""
  para_quem: ""
  oferta_inicial: ""
  prova_citavel: ""  # só com autorização
  tom_de_voz: "profissional-humano"  # ou outro

icp:
  nichos: []
  cnaes_principais: []
  cnaes_secundarios: []
  ufs: []
  municipios: []
  portes: []  # ME, EPP, etc.
  naturezas_juridicas: []
  idade_minima_anos: null
  capital_social_min: null
  sinais_de_compra: []
  sinais_de_exclusao: []

canais_permitidos:
  - instagram
  - linkedin
  - email
  # - whatsapp  # só comercial público

perfil_prospectador:
  rede_principal: instagram  # ou linkedin
  conta_aquecida: false
  idade_conta_dias: 0

limites:  # não ultrapassar hard max da skill
  seguir_ig_por_dia: 1
  dm_ig_por_dia: 1
  convites_linkedin_por_semana: 5
  emails_por_dia: 5

modo_envio: aprovacao  # aprovacao | assistido | automatico
# automatico só com limites explícitos e ≤ hard max

lgpd:
  finalidade: "prospeccao_b2b"
  base_legal: "interesse_legitimo"  # validar com jurídico
  canal_oposicao: "responder SAIR ou e-mail X"
  retencao_dias: 365

ranking:
  peso_cnae: 20
  peso_geo: 15
  peso_porte: 10
  peso_tempo: 5
  peso_presenca_digital: 15
  peso_sinais_compra: 20
  peso_contato: 10
  peso_decisor: 5
  faixa_a_min: 70
  faixa_b_min: 45
```
