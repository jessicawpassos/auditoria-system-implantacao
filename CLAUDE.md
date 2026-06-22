# CLAUDE.md — Auditoria System Implantação (Seazone)

## Propósito
Sistema de auditoria do processo de implantação/onboarding de imóveis da Seazone.
Acompanha cada imóvel desde o **ganho comercial** (contrato de gestão assinado) até a
**ativação do anúncio** nas plataformas de aluguel por temporada. Objetivo: medir SLA por
etapa, identificar gargalos e imóveis travados, e entregar um **dashboard** de acompanhamento.

## Domínio — funil de implantação
Fluxo do início ao fim:
1. **Ganho comercial** — contrato de gestão assinado pelo comercial (origem: Pipedrive, deal ganho).
2. **Implantação / Onboarding** — etapas de preparar o imóvel até ficar anunciável (a detalhar com o time).
3. **Ativação** — anúncio publicado e disponível para reserva nas plataformas de temporada.

Métricas-chave: tempo total (assinatura → anúncio ativo), tempo em cada etapa, taxa de
imóveis travados, volume por período/responsável.

Glossário:
- **Ganho**: contrato de gestão assinado.
- **Implantação/Onboarding**: processo até o imóvel ficar anunciável.
- **Ativação**: anúncio publicado e reservável.

## Stack
- Linguagem: Python 3.x
- Dashboard: Streamlit
- Análise de dados: pandas
- Fontes de dados (CONFIRMAR nomes exatos com o time de dados — não inventar tabelas/endpoints):
  - Data Lake / Athena (via MCP `data-lake`) — dados de implantação e ativação
  - Pipedrive — ganho comercial (deal ganho / contrato assinado)
  - Supabase — se aplicável

## Estrutura prevista (preencher conforme o projeto cresce)
- `app.py` — entrypoint do Streamlit
- `data/` — conexões e queries às fontes
- `requirements.txt` — dependências

## Como rodar
- Instalar dependências: `pip install -r requirements.txt`
- Rodar o dashboard: `streamlit run app.py`

## Convenções
- Conventional commits (`feat:`, `fix:`, `docs:`, etc.)
- Segredos sempre em `.env` (nunca no código) — `.env` fica no `.gitignore`.

## Nunca faça
- Nunca commitar tokens, API keys ou credenciais (data lake, Pipedrive, etc.).
- Nunca inventar nomes de tabela, colunas ou endpoints — confirmar com o time de dados.
- Nunca expor dados sensíveis de proprietários/imóveis em logs ou no repositório.
