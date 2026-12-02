# Agenda editorial — Publisher 02/12/2026

Pedido: publicar artigos Tabela do INSS da coluna publish do FFD de forma autônoma, depois da conferência final por IA, respeitando uma peça por marca/canal/dia e os slots retornados pelo servidor.

Onze artigos novos foram revisados pelo revisor-final em 02/12 e encaminhados a publish. O card atual confirma businessId tabela-do-inss e reviewPolicy autonomous; capas selecionadas têm publicationAllowed=true e nenhuma é descartada. Texto jurídico revisado preservado. O layout fornece o H1, por isso o H1 do markdown foi transferido ao title. Imagens institucionais idênticas são reutilizadas byte a byte.

Slots: período de graça18/12; cálculo da aposentadoria21/12; CNIS22/12; duração da pensão23/12; acumulação24/12; pedágios25/12; valor da pensão28/12; aposentado que trabalha29/12; rural30/12; BPC31/12; auxílio-doença01/01/2027. pubDate representa meia-noite BRT; o FFD recebe seu scheduledAt original. Mantidos os slugs SEO e a convenção nativa src/content/blog/<slug>.md, que define a URL.

Autorização do AGENTS.md: conteúdo validado pode seguir commit e push master com deploy Cloudflare. O calendário futuro depende do rebuild diário existente. Este trabalho não modifica aplicação/configuração nem atualiza as três URLs existentes cujo agendamento de revisão não está implementado. Nenhum pedido de aprovação humana.
