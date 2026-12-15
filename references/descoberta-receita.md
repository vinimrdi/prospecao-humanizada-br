# Descoberta — Dados abertos CNPJ (Receita Federal)

Fonte oficial de empresas no Brasil. Atualização mensal. **Baixar o conjunto necessário completo** (não só um arquivo solto de uma parte), conforme o filtro do alvo.

## Onde obter (conferir link vigente)

- Portal / repositório de dados da Receita e dados.gov.br (conjunto CNPJ)
- Espelho atual costuma listar pastas por competência `AAAA-MM`
- Metadados / layout oficial dos campos (PDF da Receita)

Endereços mudam; se um link quebrar, partir do portal oficial da Receita Federal e do catálogo de dados abertos.

## Arquivos típicos (todas as partes relevantes)

| Grupo | Conteúdo útil à prospecção |
|-------|----------------------------|
| **Empresas** (várias partes) | Razão social, natureza jurídica, capital social, porte |
| **Estabelecimentos** (várias partes) | CNPJ completo, nome fantasia, CNAE principal/secundários, situação, endereço, UF, município, telefone, e-mail cadastral, data de abertura |
| **Sócios** (várias partes) | Quadro societário público quando existir |
| **Simples** | Opção Simples/MEI quando filtrar porte |
| **Cnaes / Municipios** | Tabelas de domínio para decodificar códigos |

## Filtros obrigatórios a partir do config

- CNAE principal e/ou secundários do nicho
- UF e municípios atendidos
- Situação cadastral **ativa**
- Porte / natureza jurídica (quando o ICP exigir)
- Data de abertura e capital social (quando fizer sentido ao ICP)

## Campos a persistir por empresa

CNPJ, razão social, nome fantasia, CNAEs, endereço, cidade, UF, telefone e e-mail **públicos na base**, sócios quando públicos, data de abertura, **origem** (competência do arquivo), **data da extração**.

## Regras

1. Deduplicar por **CNPJ**.
2. Registrar base legal / finalidade / oposição (ver guardas legais).
3. E-mail ou telefone da base RF é ponto de partida — na etapa de enriquecimento reclassificar como confirmado / provável / não encontrado.
4. Scripts desta etapa: download, parse, filtro, dedupe — **sem envio**.

## Volume

A base nacional é enorme (dezenas de milhões de linhas). Sempre filtrar cedo (UF → município → CNAE → situação) antes de enriquecer.
