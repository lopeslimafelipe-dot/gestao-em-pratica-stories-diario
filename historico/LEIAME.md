# Historico de pautas -- como ler

`pautas.tsv` (separado por TAB) tem uma linha por candidata avaliada pela Etapa 2. Colunas:

| coluna | conteudo |
|---|---|
| data | data do roteiro/rascunho (AAAA-MM-DD) |
| id | `AAAA-MM-DD-Pnn` (candidata avaliada pela Etapa 2 no manual v3+), `-Rn` (roteiro do arquivo de saida, backfill), `-Cn` (item do rascunho da Etapa 1, backfill) |
| titulo, fonte, fato | identificacao da pauta |
| tese | tese de gestao (no backfill: primeiro destaque do roteiro ou tese sugerida no rascunho) |
| aplicacao | decisao proposta ao empresario (no backfill: ultimo destaque do roteiro) |
| area_decisao | area de decisao de gestao ("nao classificada (backfill)" nas linhas reconstituidas) |
| estado_editorial | candidata, rascunho, aprovada, pendente ou descartada |
| gravacao | "gravacao nao confirmada" ou "gravada (fonte)" |
| publicacao | "publicacao nao confirmada" ou "publicada (fonte)" |
| motivo | justificativa do estado |
| atualizado_em | data da ultima alteracao da linha |

## Estados
- **estado_editorial** descreve so a decisao da rotina: `candidata` (item do rascunho, sem destino registrado), `aprovada` (saiu em PRONTOS PARA GRAVAR), `pendente` (falta evidencia), `descartada`.
- **gravacao** e **publicacao** so mudam com registro em `confirmacoes.txt`. Arquivo gerado, commit ou aprovacao nao provam gravacao nem publicacao. `stories-metricas/` mostra stories postados num dia, mas nao qual pauta.

## Backfill de 02/11 a 30/11/2026
Reconstituido em 01/12/2026 (manual v3.2) a partir das versoes de `saidas/` e `rascunhos/` no historico do git. Linhas `-Rn` = roteiro presente no arquivo de saida do dia (estado `aprovada`); `-Cn` = item do rascunho (estado `candidata`; destino individual nao registrado). Tese e aplicacao dessas linhas sao trechos dos arquivos, nao reclassificacao.

## confirmacoes.txt
Preenchido pelo Felipe. Colunas (TAB): data_roteiro, titulo, gravada, publicada, link_ou_fonte, informado_por. E a unica prova de gravacao ou publicacao.
