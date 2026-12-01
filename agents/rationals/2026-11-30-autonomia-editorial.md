# Autonomia editorial Tabela do INSS

Pedido de Bruno em 30/11/2026: “Nova regra: TABELA DO INSS não precisa mais de
revisao humana alguma, o fluxo passa a ser autônomo do início ao fim”.

AGENTS preserva a publicação nativa por push master/Cloudflare para artigos e
mídias, sem criar espera humana de PR. A política vem do card atual do FFD,
com publicationAllowed e fontes/build/conferência; código/configuração não
ganham dispensa de revisão. Um PR especificamente solicitado continua exigindo
revisão/merge independente por agente, não pelo próprio implementador.

A cadência antiga de um post/semana conflitava com o FFD. O slot servidor passa
a ser fonte única (no máximo um por marca/canal/dia). O exemplo pubDate contém
offset BRT para impedir que meia-noite UTC antecipe o dia editorial. Corrigidas
também referências antigas ao Deploy Hook e horário inexistente: o workflow
real usa API Cloudflare, dois secrets e rebuild às09h/11hUTC.

QA: PASS git diff --check e leitura cruzada com src/pages/blog/index.astro,
src/pages/blog/[...slug].astro e scheduled-rebuild.yml. Somente documentação;
build/testes de aplicação N/A. Não há mudança de runtime neste PR. HML N/A;
deploy/publicação são verificados na execução operacional após merge.
