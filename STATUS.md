# STATUS — Daily AI News

Última atualização: 2027-01-02, por Muse.

## Correção 2027-01-02 — ordem editorial dos destaques

- Corrigido na fonte (espaço `ai-daily-news`): os destaques de cada edição passam a aparecer na ordem editorial registada em `DATA`, na lista e na cópia do WhatsApp; a relevância ordena só os restantes. Guardrail reforçado com o marcador `ORDEM EDITORIAL` (invariante 12 do AGENTS.md).

## Ao vivo agora

- **GitHub Pages**: https://foan82.github.io/daily-ai-news/ — serve a edição de 2026-12-28 no topo e a vista Podcast com o EP 01.
- **Vista Podcast verificada** (2026-12-28 de manhã, no endereço público): banner aprovado (cápsula cortada ao meio, sem texto), subtítulo único «Todas as semanas, um resumo em poucos minutos de áudio.», sem texto por baixo do banner, links de cópia da Magic Pill, toast «Link para o podcast copiado».
- **Capas de partilha**: `og-daily.jpg` (Daily) e `og-cover.jpg` (Weekly) finais, 1200×900, aplicadas.
- **Ícones**: favicon e ícone de app criados a partir da cápsula cortada (fundo quase preto), nome de app «Magic AI News» / curto «AI News», manifest incluído; o push injeta as metas no `<head>`.

## Arquitetura ativa

- Espaço Muse `ai-daily-news` = fonte da página; exportação → pacote local → push com guardrail → GitHub Pages.
- Rotina diária 06:55 e rotina semanal do áudio (domingo ≈19:50), ambas com publicação automática no GitHub.
- Guardrail no push: repõe o banner bloqueado e recusa publicar se algum invariante do AGENTS.md faltar.

## Problemas conhecidos

- **Redirect partido (lado do Renato)**: https://magicpill.studio/ai-news redireciona para `https://foan82.github.io/daily-ai-news.html`, que dá 404. Correto: `https://foan82.github.io/daily-ai-news/`. O redirect do podcast (ai-news-podcast) está certo.
- **Link público do Muse**: continua a mostrar a versão anterior do espaço; a republicação é manual (passo do Renato). O GitHub é o endereço de referência.

## Pendentes

- Renato decidir sobre o email ao OMNI Tokyo (miniatura do The Last Token); não é deste sistema, fica aqui só como nota de contexto do dia.
- Próxima execução diária: 2026-12-29, 06:55. Próximo episódio Weekly: domingo, 2027-01-03, ≈19:50.
