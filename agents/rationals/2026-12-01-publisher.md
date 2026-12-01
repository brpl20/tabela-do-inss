# Racional — Publisher 01/12/2026

Pedido original: executar a fase 9, única saída do pipeline, lendo publish sem filtro de status, respeitando slots FFD e o teto de 45 minutos. Tabela do INSS tem autonomia integral; só publicar após revisão por IA e conferência final, com mídia publicationAllowed=true. Não criar branch neste run.

Decisão: entregar 12 novos artigos Tabela em master pelo fluxo editorial nativo autorizado por AGENTS.md. Não houve mudança de aplicação/configuração. Corpo vigente preservado; H1 transferido para title e capa institucional inserida. As janelas editoriais foram respeitadas, incluindo calendário GPS a partir de15/12. Onze cards com conferência final aguardando foram devolvidos a midia, responsabilidade agent, sem pedir aprovação humana.

Deduplicação: acervo FFD e arquivos da master conferidos; não há URL exata anterior para estes12 recortes. Links internos já públicos retornaram200 por curl. Imagens obtidas por get_content_media_file, todas idênticas (SHA256 f2c4a8bdb036b07cc24d0b0408caa968471333480fdf61c876169f3ef3e9589b), PNG1200x630, inspeção visual realizada; nenhuma geração. Excluídas capas antigas de GPS nos cards que as rejeitaram. Nenhum status/reviewedAt foi alterado.

Fontes: conferências finais28–30/11 preservadas; reabertos calendário oficial INSS2026, tabela contributiva2026, EC103, Lei15415/2026, notícia oficial do13º e acervo IBGE. XLSX2025 do IBGE baixado e conferido: sobrevidas55/60/65=26.811231014253199/22.741066846168199/18.893389139332299. Sem dado de2027 inventado.

QA local: npm run build PASS (58 páginas,3 assets). Build com relógio18/12 PASS (70 páginas,4 assets); 12 páginas ausentes no build atual e presentes no futuro, H1 único, imagem/OG e sitemap. Filtro por pubDate e rebuild diário conferidos; três últimos workflows consultados success. Agendamento é por dia, dependente do primeiro rebuild elegível, não garantia do minuto09h do recibo FFD. HML não é usada neste site estático; implantação Cloudflare precisa de recibo após push.

| Card FFD | Data do slot | Slug | Mídia |
|---|---|---|---|
| wSYqefG1kLBt4ZWMGS5Qh | 2026-12-02 | aposentadoria-ultimos-salarios | yTZ6dI4ypggvf2cr7FWME |
| HBz_lPpKeCZvIpw8xlF-e | 2026-12-03 | auxilio-acidente-valor | x5YmVLDcURMs9omH_MS27 |
| SmztD4IQzLdI-9ijA2GGs | 2026-12-04 | salario-maternidade-valor-duracao | ovjG6R80XYqukZs-tv6fU |
| CF5b2bwA3mMmPLVkGOvdM | 2026-12-07 | aposentadoria-por-idade-2027 | CzUmQ7JaKDIIleLFezUDe |
| RfF6R1azy4O1KOIZEdemA | 2026-12-08 | aposentadoria-professor-inss-2027 | TXqYwe0JwERqv5NsTXZ6M |
| 8hdJOi9DzZ5a8GKsPGlI5 | 2026-12-09 | aposentadoria-invalidez-valor | ucf1gHsxmAtB2wBDRgaJf |
| RYPZVYm3VKPOr0o4d93r6 | 2026-12-10 | carencia-inss-tabela-beneficios | _tz3DF2kGj9NIgP4oELWz |
| 8tcMdbMuU6rKQDrolSjmG | 2026-12-11 | extrato-pagamento-inss | WScyZGr_PatgVxIQCN8Qo |
| ahcRlxLJHeuLE3bqdqinA | 2026-12-14 | pagamento-inss-dezembro-2026 | GwGpQQEH1pYKqOVCaF9nc |
| PmLnmMfc1a0eNvnziXMw3 | 2026-12-15 | fator-previdenciario-2027 | 5QwhukG-cplPjOn5HZkNe |
| Ma_wKPYOHV955Vz7scfaH | 2026-12-16 | calendario-gps-2027 | 57w6bQORZ7uij3ifiyPDp |
| akpDsN2cxrxM_n-GJwiPN | 2026-12-17 | desconto-inss-13-salario | _t1Jc6NzAMZ3Ymd-WfJRn |

