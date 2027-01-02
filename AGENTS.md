# AGENTS.md — Daily AI News

Contrato de operação para qualquer agente (Muse ou outro) que trabalhe nesta página.
Lê isto antes de tocar no repositório. Estas regras existem porque já houve um retrocesso real (ver CHANGELOG, 2026-12-28).

## O sistema

- **Produto**: página pública «Daily AI News» (Magic Pill AI Learning Studio), com duas vistas ligadas por um toggle: Daily AI News (edições diárias) e Podcast (Weekly AI News in Audio, episódios semanais).
- **Endereço público**: https://foan82.github.io/daily-ai-news/ (GitHub Pages, branch `main`, raiz).
- **Links curtos oficiais** (são estes que os botões Copiar colam):
  - Daily: https://magicpill.studio/ai-news
  - Podcast: https://magicpill.studio/ai-news-podcast

## Fontes de verdade

1. **Conteúdo e código da página**: o espaço Muse `ai-daily-news` (web artifact). É dele que sai o `index.html`, via exportação. Alterações duradouras à página fazem-se **no espaço**, nunca só no HTML exportado.
2. **Arquivo de notícias**: base Notion «Daily AI News» (acesso interno limitado só a essa base). Backup local em SQLite fora deste repositório.
3. **Este repositório**: espelho publicado da página + documentação do sistema. Publicar aqui é fazer `push` do pacote para `main`; o GitHub Pages serve a partir daí.

## Ativos bloqueados (não substituir sem decisão expressa de Renato)

- **Banner do podcast**: cápsula arco-íris cortada exatamente ao meio, com as duas metades ligadas só pelas barras luminosas da onda sonora, sem texto nenhum. Ficheiro aprovado: `weekly-arte-banner.webp` (2400×1200, 2:1), guardado fora do repo em `~/workspace/podcasts/capas-finais/`. O push repõe este banner automaticamente se o HTML exportado trouxer outro.
- **Capas de partilha** (4:3, fundo quase preto, título com os A em Λ, assinatura `magicpill.studio` minúscula centrada em baixo):
  - `og-daily.jpg` — capa do Daily, servida como og:image de `index.html`.
  - `og-cover.jpg` — capa do Weekly, servida como og:image de `podcast.html`.
- **`podcast.html`**: página de partilha do podcast; redireciona para a vista Podcast e carrega as og tags do Weekly. Não alterar sem verificar o redirect e as metas.
- **Ícones da página** (favicon e ícone de app, a partir da arte aprovada da cápsula cortada): `apple-touch-icon.png` (180×180), `favicon-192.png`, `favicon-512.png`, `favicon.ico`, `icon-1024.png` e `manifest.webmanifest`. Nome de app transversal ao Daily e ao Weekly: **Magic AI News** (nome curto: **AI News**). O push injeta as ligações e metas dos ícones no `<head>` se a exportação não as trouxer.

## Invariantes da página (o push verifica e recusa se faltarem)

1. Subtítulo da vista Podcast: `Todas as semanas, um resumo em poucos minutos de áudio.`
2. Na vista Podcast não existe texto descritivo por baixo do banner: subtítulo único em cima, depois o banner, depois os episódios (sem bloco `show-info`/`show-desc`).
3. Botão Copiar do Daily cola o bloco com o link `https://magicpill.studio/ai-news` a abrir o bloco, neste formato exato: `*DAILY AI NEWS*`, data em itálico, link da página, **linha em branco**, cada notícia como `*título*` (bold WhatsApp, **sem seta**) seguida do link, **linha em branco entre cada notícia** e **linha em branco antes do disclaimer** `_Conteúdo criado com assistência de IA generativa._` O texto é **gerado no momento do clique a partir do array DATA** (edição atual = `latestDay`, primeiros 5 na ordem editorial, ver invariante 12). **É proibido voltar a um bloco estático tipo DAY_SUMMARY**: foi essa a causa da dessincronização de 2026-12-28 (a cópia trazia uma notícia de ontem); o guardrail recusa publicar se `DAY_SUMMARY` existir.
4. Botão Copiar do episódio cola o texto com `https://magicpill.studio/ai-news-podcast`.
5. Mensagem de confirmação do episódio: `Link para o podcast copiado`.
6. Mensagens de confirmação (toast) largas, ajustadas ao texto (`width: max-content`, até quase à largura do ecrã), para não partirem em três linhas.
7. Banner sem distorção: a caixa usa a proporção do ficheiro aprovado com `object-fit: cover`; as bordas da imagem acabam na cor do fundo da página (#0a0c0e) e há margem por cima da cápsula para o brilho ficar completo.
8. Áudio dos episódios só para ouvir no leitor da página, sem botão nem link de download.
9. Linhas de episódio sem imagem: «EP 0X», intervalo da semana, duração, botão play redondo à direita e botão de copiar ao lado do play.
10. A vista Daily mantém-se como aprovada: identidade Magic Pill, 5 visíveis por dia (destaques primeiro), teto de 20 por dia, resto em arquivo pesquisável.
11. Favicon e ícone de app presentes no `<head>` (apple-touch-icon, favicon, manifest), com o nome de app «Magic AI News» em `apple-mobile-web-app-title`.
12. **Ordem editorial dos destaques**: em cada edição, os itens marcados como destaque aparecem exatamente na ordem em que estão no array `DATA` (a ordem editorial registada), tanto na lista visível como no texto do botão Copiar. A pontuação interna de relevância ordena **só** os itens não-destaque. O código traz o marcador `ORDEM EDITORIAL` junto à função de ordenação e o guardrail recusa publicar uma exportação sem esse marcador. (Defeito corrigido a 2027-01-02: a relevância reordenava os destaques e a Anthropic/Sift caiu de 3.º para 5.º na edição desse dia; já tinha acontecido a 2026-12-29 e 2027-01-01.)

## Fluxos de atualização

- **Diário (≈06:55 Lisboa)**: a rotina pesquisa, regista no Notion e no backup, atualiza o espaço, exporta o HTML, copia para o pacote e faz push com o helper. O helper corre o guardrail antes de publicar.
- **Semanal (domingo ≈19:50 Lisboa)**: a rotina produz o episódio, adiciona-o à vista Podcast no espaço (topo da lista), exporta, copia e faz push com o mesmo guardrail.
- **Manual**: qualquer alteração de código/estrutura faz-se primeiro no espaço (`artifact.edit`), depois exporta-se e publica-se. Correções só no HTML exportado são temporárias por definição: a exportação seguinte apaga-as. Se fizeres uma correção urgente no HTML, replica-a no espaço na mesma sessão.

## Guardrail de publicação

- O comando de push (`github_daily_news.py push <pacote>`) verifica os invariantes e repõe o banner bloqueado antes de criar o commit. Se algum invariante falhar, **não publica** e devolve a lista de falhas.
- Nunca contornar o guardrail à mão (nem commits manuais com outro conteúdo). Se o guardrail recusar, a correção faz-se na fonte (o espaço), não no espelho.
- Depois de cada push, confirmar no endereço público que a edição/episódio novo está visível e que os invariantes se mantêm.

## Regras de conteúdo herdadas

- PT-PT sempre, sem travessões longos. Nome «Daily AI News» em todo o lado; na vista Podcast o título da página é «Weekly AI News».
- Weekly AI News in Audio: no máximo 2 minutos e pouco, tom motivante, sem alarmismo.
- Republicação do link público do Muse é um passo manual separado (Renato); o GitHub é a via automática.

## Se algo correr mal

1. Não publicar por cima do erro. 2. Registar o incidente no CHANGELOG com causa e correção. 3. Atualizar o STATUS.md. 4. Se a causa for uma fonte errada, corrigir a fonte, não o sintoma.
