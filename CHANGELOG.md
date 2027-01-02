# CHANGELOG — Daily AI News

## 2027-01-02 — Ordem editorial dos destaques (correção na fonte)

- **Problema (verificado ao vivo por Muse):** na edição de 2 de janeiro, a Anthropic/Sift aparecia em 5.º em vez de 3.º, atrás da OpenAI e do RAISE Act. Os dados em `DATA` estavam na ordem editorial certa.
- **Causa:** a página reordenava dentro de cada dia por uma pontuação interna de relevância, tanto no render da lista como em `daySummaryText()` (botão Copiar). Segurança pesa 0 nessa pontuação, por isso o item descia. Mesmo mecanismo que baralhou 2026-12-29 e 2027-01-01.
- **Correção (aprovada por Renato):** aplicada na fonte (o espaço `ai-daily-news`): nova ordenação `editorialOrder` nos dois sítios, destaques primeiro na ordem de `DATA`, relevância só para os restantes, com o marcador `ORDEM EDITORIAL` no código.
- **Prevenção:** o guardrail do push passa a exigir o marcador `ORDEM EDITORIAL` como invariante e o AGENTS.md ganhou o invariante 12 com esta regra.

## 2026-12-28 — Seta removida dos títulos da cópia

- A pedido de Renato, cada notícia no bloco copiado do Daily passa a ser só `*título*` a bold e o link, sem a seta `→` inicial. Invariante do guardrail atualizado em conformidade.

## 2026-12-28 — Cópia do Daily dessincronizada (causa e correção)

- **Problema (reportado por Renato):** o botão Copiar trazia uma notícia de ontem em vez da edição de hoje.
- **Causa:** o texto da cópia vinha de um bloco estático `DAY_SUMMARY`, separado dos dados das notícias; a lista atualizava, o bloco não.
- **Correção:** `DAY_SUMMARY` eliminado. `daySummaryText()` gera o texto no clique a partir do array `DATA` (edição `latestDay`, primeiros 5 por relevância), no formato aprovado. Verificado por simulação do código real: a cópia de hoje devolve exatamente as 3 notícias da edição de 28 de dezembro.
- **Prevenção:** o guardrail do push recusa publicar se `DAY_SUMMARY` existir no HTML.

## 2026-12-28 — Formato da cópia do Daily com parágrafos

- O bloco copiado do Daily passa a ter linha em branco entre o link geral e as notícias, títulos a bold (`→ *título*`), linha em branco entre cada notícia e linha em branco antes do disclaimer. Formato registado como invariante no AGENTS.md e verificado pelo guardrail do push.

## 2026-12-28 — Favicon e ícone de app

- Criados favicon (ico + PNG 192/512) e ícone de app (apple-touch-icon 180×180, master 1024) a partir da arte aprovada da cápsula cortada, mais `manifest.webmanifest`.
- Nome de app transversal: «Magic AI News» (curto: «AI News»), em `apple-mobile-web-app-title` e no manifest.
- O guardrail do push passa a injetar as ligações/metas dos ícones no `<head>` quando a exportação não as trouxer, e a verificá-las como invariante.

## 2026-12-28 — Arquitetura anti-retrocesso

- Criados `AGENTS.md` (contrato de operação, invariantes, fluxos) e `STATUS.md` (estado vivo) no repositório.
- O push passou a correr um guardrail: repõe o banner bloqueado do podcast a partir do ficheiro aprovado e recusa publicar se algum invariante faltar.
- Rotinas diária e semanal atualizadas para este fluxo.

## 2026-12-28 — Incidente: retrocesso da vista Podcast

- **Sintoma**: de manhã, a página pública voltou a mostrar a vista Podcast antiga (banner original, subtítulo antigo, texto duplicado por baixo do banner, links de cópia antigos).
- **Causa**: as correções da madrugada foram aplicadas ao HTML exportado, mas a fonte da página é o espaço Muse `ai-daily-news`, que ainda tinha a versão antiga. A rotina diária das 06:55 exportou o espaço e escreveu por cima das correções, e o push publicou essa versão.
- **Correção**: correções aplicadas na fonte (o espaço), nova exportação e novo push; verificação ponto a ponto no endereço público.
- **Prevenção**: guardrail no push + regra no AGENTS.md: alterações duradouras fazem-se no espaço, nunca só no HTML exportado.

## 2026-12-28 — Vista Podcast fechada (madrugada)

- Banner novo só com a imagem (cápsula cortada ao meio pela onda sonora), sem título; proporção corrigida sem distorção, margem por cima para o brilho completo, bordas fundidas na cor do fundo.
- Texto único em cima: «Todas as semanas, um resumo em poucos minutos de áudio.»; removido o descritivo duplicado por baixo do banner.
- Links de cópia passam a ser os da Magic Pill: /ai-news e /ai-news-podcast. Toast do episódio: «Link para o podcast copiado». Toasts mais largos.
- Capas de partilha finais aplicadas: Daily e Weekly em 4:3, A em Λ, assinatura magicpill.studio.

## 2026-12-28 — Migração para o GitHub

- Repositório público Foan82/daily-ai-news criado; GitHub Pages ativo em https://foan82.github.io/daily-ai-news/.
- Publicação automática ligada nas rotinas diária e semanal. Token fine-grained limitado a este repositório, guardado no cofre seguro.
