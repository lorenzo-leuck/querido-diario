# Evidências — Datalins (#1101)

Coletas locais realizadas em 25/12/2026, sem persistência na infraestrutura de produção.

## Resultados

| Município (IBGE) | Última edição | Intervalo de 01 a 23/12/2026 | Inventário histórico preliminar |
| --- | ---: | ---: | ---: |
| Cachoeirinha/TO (1703826) | 842 (22/12, data do portal) | 13 PDFs | 866 registros |
| Praia Norte/TO (1718303) | 648 (23/12) | 13 PDFs | 682 registros |
| Riachinho/TO (1718550) | 555 (18/12) | 8 PDFs | 586 registros |
| Total | 3 PDFs | 34 PDFs | 2.134 registros únicos |

- Os 34 arquivos da coleta por intervalo são PDFs válidos. O número da edição foi localizado no texto de todos os PDFs; 33 de 34 datas conferem com a primeira data de publicação encontrada na primeira página.
- **Exceção:** Cachoeirinha, edição 842: portal informa 22/12/2026, mas o cabeçalho do PDF mantém 18/12. O decreto está datado de 22/12, e a data de criação e horário registrado na assinatura do PDF também são de 22/12. Foi mantida a data do portal. O recorte do cabeçalho documenta a divergência.
- O inventário histórico é preliminar, realizado antes do ajuste que extrai o link PDF diretamente da página da edição; o código de busca e paginação não mudou. As URLs dos arquivos nesse inventário são as anteriores ao ajuste. Não houve download integral dos PDFs históricos.
- As imagens em `prints/` são recortes reais dos cabeçalhos dos três PDFs da última edição, não são mockups.
- Suíte completa: 138 testes aprovados, incluindo 11 novos; seis avisos de depreciação existentes.

## Arquivos
- `ultima-edicao/`: logs e CSVs da coleta da última edição.
- `intervalo/`: logs e CSVs da coleta de 01 a 23/12/2026 com a implementação final.
- `inventario-preliminar/`: logs e CSVs do inventário de metadados, sem download integral.
- `testes.log`: saída real de pytest.
- `prints/`: imagens dos cabeçalhos dos PDFs.

Os caminhos locais dos logs foram substituídos por um marcador, sem alteração dos resultados. Desenvolvimento e testes com auxílio de IA.
