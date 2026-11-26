# CLAUDE.md — Raio-X da Classe Creator

Contexto completo do projeto para o Claude Code. Leia este arquivo sempre antes de fazer qualquer mudança.

@AGENTS.md

**Código legado (somente-leitura):** `../raio-x-classe-creator` — clone do Streamlit. Usar como referência para portar lógica de negócio, tipologia e prompts. NUNCA editar, commitar ou dar push nesse clone.

---

## O QUE É O PROJETO

**Raio-X da Classe Creator** é uma ferramenta open-source de auditoria algorítmica do YouTube Brasil, derivada da dissertação de mestrado de Filipe Severo (PUCRS/FAMECOS, 2026).

- **URL atual:** https://raiox.classecreator.com
- **Repo principal:** github.com/FiSeveroo/raio-x-classe-creator
- **Repo do coletor:** github.com/FiSeveroo/coletor-youtube
- **Braço institucional:** Observatório Classe Creator (núcleo de pesquisa da Classe Creator)
- **Contexto amplo:** Classe Creator é um projeto de pesquisa, formação e pensamento crítico sobre plataformização, fundado por Filipe Severo. Tagline: "A Revolução não cabe no feed."

---

## STACK (no ar desde 2/out/2026)

- **Site:** Next.js 16 (App Router) + TypeScript, Tailwind + shadcn/ui, next-intl (PT sem prefixo, /en, /es) — branch `nextjs`, hospedado na Vercel (`raiox.classecreator.com`)
- **Banco:** Supabase (Postgres) — corpus, Termômetro, erros e contas
- **APIs externas:** YouTube Data API v3; Anthropic API — Claude Haiku 5.5 (classificação) e Sonnet 5.5 (leituras qualitativas) desde 17/nov/2026; antes, Haiku 4.5 e Sonnet 4.6
- **Coletores:** Python + GitHub Actions no `main` (Termômetro, 2x/dia; importador; export semanal em Releases) e o repo `FiSeveroo/coletor-youtube` (coletor original da dissertação)
- **Contas:** Supabase Auth (link mágico ou senha) + e-mails pela Resend; anti-robô: Cloudflare Turnstile (cookie assinado de 24 h)
- **Visitas:** Vercel Web Analytics (sem cookies)
- **Licenças (17/nov/2026):** código GNU AGPL-3.0 (`LICENSE`); dados do corpus CC BY 4.0 (`LICENCA-DADOS.md`)
- **Legado:** o app Streamlit (`app.py`, ~6500 linhas) segue no `main` como referência somente-leitura para lógica, tipologia e prompts

---

## ARQUITETURA DA FERRAMENTA

A ferramenta tem **5 módulos de análise** + páginas institucionais:

### Módulos de análise

1. **A Lupa** (`/lupa`) — Análise de UM vídeo específico
   - Input: URL do YouTube
   - Processo: busca metadados via YouTube API, classifica com Claude Haiku na tipologia dupla
   - Output: classificação Eixo A (produtor) × Eixo B (conteúdo) + justificativa sociológica
   - Custo: ~1 chamada Anthropic Haiku

2. **Dossiê do Canal** (`/dossie`) — Análise de UM canal
   - Input: @handle ou URL do canal
   - Processo: busca 50 vídeos recentes, calcula sintomas estruturais (frequência, duração, padronização), classifica canal + conteúdo predominante, mapeia rede de canais recomendados
   - Output: perfil completo do canal com "leitura final" (contradição entre auto-apresentação e dados)
   - Custo: ~2-3 chamadas Anthropic Haiku + 1 Sonnet

3. **Termômetro do Em Alta** (`/termometro`) — Análise longitudinal do trending BR
   - Automatizado via GitHub Actions (2x/dia)
   - Coleta 13 endpoints: geral + 12 categorias válidas para BR
   - Frontend só EXIBE dados coletados (dashboards, séries temporais)
   - Aqui está o achado da **inauditabilidade estrutural** (ver seção abaixo)

4. **Disputa de Narrativa** (`/disputa`) — Auditoria de tema
   - Input: palavra-chave (ex: "reforma trabalhista")
   - Processo: busca YouTube, classifica os 50 primeiros resultados (`buscarNoYoutube`, `maxResultados = 50` em `src/lib/disputa/busca.ts`), compara com baseline do Termômetro
   - Output: quem ganhou visibilidade neste tema, quem ficou de fora (com chi-quadrado)

5. **Voz da Base** (`/voz`) — Análise qualitativa de comentários
   - Input: URL do vídeo
   - Processo: coleta 100 comentários (order=relevance), classifica em 6 dimensões via Sonnet
   - Output: distribuição por dimensão, síntese qualitativa, "contradição detectada" (comparando com dossiê do canal se existir)

### Páginas institucionais

- **Home** (`/`) — apresentação da ferramenta, tipologia, módulos, FAQ, agenda de pesquisa, como citar
- **Sobre** (`/sobre`) — sobre projeto, Observatório, Classe Creator, Filipe
- **Biblioteca de Pesquisa** (`/biblioteca`) — corpus longitudinal público (todas as análises canônicas)

---

## TIPOLOGIA DUPLA (o coração metodológico)

Toda a ferramenta classifica vídeos/canais em DOIS eixos independentes.

### EIXO A — PRODUTOR (quem produz?)

10 categorias (códigos EXATOS gravados no Supabase — conferidos no tipologia.py em 29/set/2026):
- `midia_tradicional` — Emissoras, jornais, grandes marcas de mídia
- `produtora_digital` — MCNs, produtoras nativas digitais, operando múltiplos canais
- `youtuber_profissional` — Criador individual profissionalizado
- `criador_casual` — Cria com regularidade mas não profissionaliza
- `usuario_comum` — Uploads esporádicos, sem projeto de canal
- `instituicao` — Governos, universidades, ONGs, entidades reguladoras
- `musico` — Artistas musicais e gravadoras
- `marca` — Empresas fora da mídia (inclui clubes esportivos)
- `reaproveitamento` — Republicação de conteúdo alheio
- `outros` — Casos residuais

### EIXO B — CONTEÚDO (que tipo de trabalho?)

10 categorias:
- `informativo`, `entretenimento_roteirizado`, `jogos`, `esportivo`, `musical`, `promocional`, `vlog`, `educativo`, `experimental`, `outros`

**IMPORTANTE:** A tipologia foi desenvolvida na dissertação. Fonte canônica: `tipologia.py` no repo legado. Porte em `src/lib/tipologia.ts` — rodar `npm run verificar:tipologia` depois de qualquer mudança em um dos dois (o coletor Python continua usando o `.py`).

---

## O ACHADO CIENTÍFICO: INAUDITABILIDADE ESTRUTURAL

O maior achado do projeto (e base do artigo para a Convergence, deadline abstract 1/out/2026):

**O endpoint `mostPopular` da YouTube Data API v3 NÃO é auditável de forma fidedigna.**

**Evidência revisada em 9/nov/2026** (branch `analises`, `sobreposicao-retrospectiva/RELATORIO.txt`; coletas 30–129, 29/mai a 17/jul/2026). O número antigo ("99 snapshots, 8.264 comparações, 100% de exclusão") foi retirado: o coletor removia repetidos consultando o geral primeiro (`coletor.py:127`), então a sobreposição dava zero por construção, e a origem do 8.264 não foi localizada.
- **Medido:** em Filmes, Automóveis, Animais, Esportes, Notícias e Ciência, a sobreposição com o geral é nula ou de no máximo 3 vídeos por coleta. Filmes e Automóveis: 0 nas 100 coletas.
- **Não medível nessa série:** Música, Jogos, Pessoas e blogs, Comédia, Entretenimento, Tutoriais. Só há teto, e ele é frouxo.
- **Composição do geral por categoryId atual** (4.781 de 5.000 linhas identificadas): Jogos 38,2%, Música 36,0%, Entretenimento 12,5%, Pessoas e blogs 7,2%, Filmes 5,4%, Esportes e Notícias 0,1% cada. O geral NÃO exclui Música.
- **Os filtros não são categorias puras:** só Música (90%), Jogos (84%), Notícias (64%) e Pessoas e blogs (57%) têm maioria do próprio categoryId; Tutoriais tem 0,2%. Filtros também repetem vídeos entre si.
- **Série nova** (sem remoção de repetidos, tabelas novas aprovadas pelo Filipe em 9/nov/2026) é que mede de verdade.

Isso significa que qualquer pesquisa acadêmica que use `chart=mostPopular` sem filtro está estudando uma seleção algorítmica opaca, não "o que é popular no YouTube".

**Conceito cunhado:** *structural inauditability* — sistemas que se apresentam como uma coisa e fazem outra, e essa divergência só é detectável por teste empírico que a documentação não orienta.

---

## PRINCÍPIOS METODOLÓGICOS (INVIOLÁVEIS)

1. **Nunca inferir dados que não temos** — se não dá para saber, mostrar "sem dados"
2. **Auditabilidade primeiro** — todo cálculo precisa ser explicável e reproduzível
3. **Corpus público longitudinal** — todas as análises viram parte do corpus (não são efêmeras)
4. **Versionamento canônico** — análises repetidas de mesmo objeto criam novas versões, antiga preservada
5. **Zero dado pessoal de quem não tem conta** (reescrito pelo Filipe em 17/nov/2026; antes: "zero coleta de dado pessoal do usuário — sem nome, email, IP"). Quem cria conta fornece só o e-mail, usado apenas para entrar; ele nunca aparece no site, no corpus nem no export
6. **Transparência sobre limitações do algoritmo** — Voz da Base tem disclaimer explícito sobre modelo poder errar em ironia/regionalismo
7. **Termos técnicos preservados** em traduções (endpoint, mostPopular, Shorts)
8. **Marcas mantidas em todos os idiomas** (Raio-X, Classe Creator, Observatório)

---

## SISTEMA DE VERSIONAMENTO E CORPUS

- Cada análise tem `canonica = True/False` e `versao_numero`
- Análise nova de objeto existente:
  1. Marca versão atual como `canonica = False`
  2. Cria nova com `canonica = True` e `versao_numero + 1`
- Peso da atualização cresce exponencial: 1, 2, 4, 8 slots (protege orçamento coletivo)
- Cooldown de X dias entre atualizações do mesmo objeto

---

## LIMITES DE USO

**Por sessão de usuário:**
- Lupa: 15 análises
- Disputa: 3 buscas
- Dossiê: 5 dossiês
- Voz da Base: 5 análises

**Diários globais (todos os usuários somados):**
- Lupa: 80, Disputa: 30, Dossiê: 40, Voz: 25

Existe carrinho de sessão que agrupa análises feitas e permite exportar como XLSX ao final.

**Com conta (17/nov/2026):** o dobro dos limites por sessão, contado por conta e por dia (UTC) — Lupa 30, Disputa 6, Dossiê 10, Voz 10 —, ou limite personalizado definido no painel "Contas". Os diários globais valem para todos. A partir de 80% do limite: aviso + pop-up 1x/dia (sem conta → criar conta; com conta → WhatsApp do Filipe, número só para quem tem conta).

---

## DADOS SENSÍVEIS / SECRETS

O projeto precisa das seguintes variáveis de ambiente:

```
YOUTUBE_API_KEY=          # YouTube Data API v3
ANTHROPIC_API_KEY=        # Claude Haiku + Sonnet
SUPABASE_URL=
SUPABASE_PUBLISHABLE_KEY= # Para leitura (frontend)
SUPABASE_SECRET_KEY=      # Coletor (escrita) e, desde 17/nov/2026, contas no servidor do site
TURNSTILE_SITE_KEY=       # Cloudflare Turnstile pública
TURNSTILE_SECRET_KEY=     # Cloudflare Turnstile privada
SENHA_PAINEL_INTERNO=     # Senha simples para /termometro?painel
```

---

## IDENTIDADE VISUAL (Classe Creator)

Diretrizes confirmadas pelo Filipe em 29/set/2026. As cores do app Streamlit (#00E87A, #7B2FFF, #FF5C1A) estavam ERRADAS — não usar.

**UX/UI: redesenhar do zero.** O backend e a metodologia do Streamlit são para copiar fielmente; a interface NÃO. Não replicar layout, ordem de seções ou componentes do app.py só porque existiam — pensar a experiência de novo.

**Cores e papéis:**
- Fundo predominantemente escuro — `#0a0a0a` (superfícies `#111111`, `#1a1a1a`); texto `#F5F0E8`
- Verde `#27D337` — títulos de seções principais e botões (também Eixo A)
- Roxo `#560BF2` — blocos de seção amplos (fundo) e títulos secundários (também Eixo B)
- Laranja `#D36C27` — CTAs de impacto e avisos importantes

**Contraste (acessibilidade):** `#560BF2` sobre o fundo escuro tem contraste ~2,5:1 — não serve para texto pequeno. Usar o roxo como FUNDO de bloco (texto claro por cima, ~7:1) e o tom clareado `--cc-roxo-texto` quando o roxo precisar ser cor de texto. Botões verdes e laranjas levam texto escuro.

**Tema:** Dark mode profundo, obrigatório.

**Tipografia:**
- Títulos: Gunterz Black (licença comercial confirmada pelo Filipe; `public/Gunterz-Black.otf`, classe `font-display`)
- Corpo: DM Sans (`@fontsource-variable/dm-sans`)
- Rótulos: `label-caps` (DM Sans em caixa alta). Space Mono foi removida.

**Fonte única do design system (1/out/2026):** repositório `FiSeveroo/escola-classe-creator` (branch `main`). Copiados sem alteração: `src/app/globals.css` (até o bloco "RAIO-X — complementos"), `src/components/ui/*` (exceto `accordion` e `table`, adicionados pela CLI do shadcn no mesmo estilo), `src/components/brand/{Brand,Logo}.tsx`, `src/lib/utils.ts`, `public/brand/{logo,textura}.webp`, `public/Gunterz-Black.otf`. Ao mudar a identidade, mudar primeiro na Escola e recopiar.
- Usar: `SectionTitle` (títulos de seção), `BrandBlock` (bloco roxo com textura), `Button` (`variant="cta"` = laranja), `Eyebrow`, `Logo`; utilitários `font-display`, `label-caps`, `bg-textura`; cores só via classes `cc-*`.
- Proibido: hex solto no código (exceção: `src/lib/marca.ts`, espelho dos tokens para metadata/OG), outras fontes, logo recriado em texto, textura em ladrilho.

**Logo:** `public/brand/logo.webp` via `<Logo />`. Ícone do site (`src/app/icon.png`) gerado a partir dele.

**Estética:** Manifesto urbano-digital. Layout clínico, direto. Sem ornamentação.

---

## TEXTOS DO SITE

Existe uma planilha `TEXTOS_RAIOX_PARA_TRADUZIR.xlsx` com 286 textos do site organizados por módulo, já com traduções sugeridas em EN e ES. Usar como fonte da verdade para copy da nova versão.

---

## OBJETIVO DA MIGRAÇÃO (do Streamlit para Next.js)

**Por que migrar:**
1. Streamlit tem limitações visuais severas — CSS engessado, cara de "dashboard científico"
2. Mobile fica sofrível
3. SEO zero (Streamlit é invisível pro Google)
4. Cada interação recarrega a página inteira
5. Compartilhamento de análises específicas via URL não funciona bem

**Ganhos esperados:**
1. Design profissional real (nível de site institucional)
2. Mobile-first nativo
3. Links de análises viram cards ricos no Twitter/LinkedIn (Open Graph)
4. Multi-idioma (PT + EN + ES) via i18n nativo
5. Performance drasticamente melhor
6. Preparação para lançamento internacional (Digital Methods Initiative em Amsterdam, artigo Convergence)

**O que NÃO muda:**
- Backend do coletor (Python + GitHub Actions) permanece intocado
- Supabase (banco) permanece intocado — só troca quem consome
- Lógica de negócio (tipologia, classificação, cooldowns) preservada
- Prompts para Claude Haiku/Sonnet preservados

---

## CONTEXTOS ACADÊMICOS RELEVANTES

**Colaboradores/interlocutores atuais:**
- Prof. Gustavo Fischer (UFRGS/FABICO) — coautor do artigo Convergence
- Prof. Rafael Grohmann (Univ. Toronto) — orientador acadêmico, INCT Soberania Informacional
- Prof. André Pase (PUCRS/FAMECOS) — vai usar Raio-X em disciplina 2026/2
- Prof. Julice Salvagni (UFRGS) — políticas públicas
- Marcelo Alves (PUC-Rio/CondadoLab) — desenvolvimento metodológico
- Willian Araújo, Raquel Recuero (UFRGS) — métodos digitais
- Richard Rogers (Univ. Amsterdam / Digital Methods Initiative) — próximo contato pós-tradução

**Marcos temporais:**
- Out/2026: apresentação no 4S (Canadá)
- 1/out/2026: deadline abstract Convergence
- 13/nov/2026: apresentação Raio-X em aula do Fischer (turma Beiguelman)
- Nov/2026 em diante: lançamento internacional (após tradução EN + ES)

---

## PLANO DE MIGRAÇÃO (concluído) E ESTADO

### Fase 1 — Fundação
1. Criar projeto Next.js 16 com App Router + TypeScript
2. Instalar Tailwind, shadcn/ui, Supabase JS client, react-plotly.js ou Recharts
3. Configurar tema dark, cores Classe Creator, tipografia
4. Criar layout com sidebar responsiva
5. Configurar i18n (PT + EN + ES) usando next-intl
6. Conectar Supabase (leitura)
7. Portar páginas institucionais: Home, Sobre, Biblioteca

### Fase 2 — Módulos
8. Portar Lupa (API route para chamar YouTube + Anthropic)
9. Portar Dossiê (mais complexo, mais campos)
10. Portar Termômetro (dashboards com Recharts)
11. Portar Disputa
12. Portar Voz da Base

### Fase 3 — Fechamento
13. Integrar Cloudflare Turnstile (widget React + verificação server-side)
14. Sistema de carrinho de sessão + export XLSX
15. SEO + Open Graph tags para compartilhamento
16. Deploy Vercel + domínio raiox.classecreator.com
17. Testes E2E básicos
18. Comparação lado a lado com Streamlit antes de aposentar

### Estado (atualizar a cada fase)
- **Fase 1 — concluída**. Leitura do Supabase de produção testada em 1/out/2026 (contadores, 4 abas da Biblioteca, página e imagem OG de análise). Next.js 16 + next-intl (PT sem prefixo, /en, /es), tema, Home, Sobre, Biblioteca (4 abas, só leitura) e página por análise de vídeo (`/biblioteca/video/[id]`, com imagem Open Graph).
- **Repaginada da UX (30/set–1/out/2026):** a barra lateral virou cabeçalho com painel "Módulos" + rodapé completo; Home reorganizada como narrativa (hero com CTA laranja, faixa do corpus, bloco roxo com as duas perguntas, módulos em linhas numeradas).
- **Git:** o código novo vive no branch `nextjs` do repo `FiSeveroo/raio-x-classe-creator` (histórico separado do Streamlit). NUNCA enviar para o `main`: lá rodam o Streamlit e os workflows agendados do coletor, do importador e da exportação semanal, que o GitHub só executa no branch padrão.
- **Fase 2 — Lupa portada (1/out/2026):** `src/lib/lupa/` (youtube, prompt, classificar, registro) + `src/app/[locale]/lupa/`. Resultado abre em `/biblioteca/video/[id]`. Testada de ponta a ponta com gravação real no corpus (registro 20). Fidelidade conferida por `npm run verificar` (tipologia + prompt idênticos ao app.py). Pendências e diferenças em `messages/REVISAO.md`.
- **Fase 2 — concluída em 1/out/2026:** os 5 módulos portados e testados com gravação real no Supabase. Dossiê (`src/lib/dossie/`, resultado em `/biblioteca/canal/[id]`), Termômetro (`src/lib/termometro/`, painel com senha e CSV em `/api/termometro/csv`), Disputa (`src/lib/disputa/`, resultado em `/biblioteca/tema/[id]`), Voz da Base (`src/lib/voz/`, resultado em `/biblioteca/voz/[id]`). Todas as abas da Biblioteca abrem a análise completa. `npm run verificar` confere tipologia, todos os prompts (Lupa, Dossiê ×3, Disputa, Voz) e sintomas contra o legado. Diferenças deliberadas e pendências de decisão em `messages/REVISAO.md`.
- **Fase 3 — concluída (1–2/out/2026):** Turnstile, carrinho/XLSX e deploy na Vercel (conta Hobby "fiseveroo's projects", projeto `raio-x-classe-creator-v2`, Production Branch = `nextjs`). O projeto `raiox-redirect` (repo `FiSeveroo/raiox-redirect`, redireciona para o Streamlit) fica como rollback por algumas semanas depois do lançamento público.
- **VIRADA FEITA em 2/out/2026:** `raiox.classecreator.com` aponta para o projeto Vercel `raio-x-classe-creator-v2` (branch `nextjs`). Links antigos `?m=` redirecionam para os módulos. Rollback: devolver o domínio ao projeto `raiox-redirect` (Streamlit). Indexação: `robots.txt` libera só o domínio oficial (bloqueia *.vercel.app), sem precisar de variável. Streamlit Cloud neutralizado em 2/out/2026: chaves do Supabase removidas dos Secrets do app (cópia guardada pelo Filipe, fora do Git); o app abre mas não grava. Rollback do Streamlit exige recolar as chaves.
- **Workflows do `main` (19/out/2026, PR FiSeveroo/raio-x-classe-creator#2, merge `24b8014`):** todos fixados em `runs-on: ubuntu-24.04` (o `ubuntu-latest` virou Ubuntu 26) e actions em Node 24 (`checkout@v5`, `setup-python@v6`, `upload-artifact@v6`). Subir para Ubuntu 26 ou majors novas = teste deliberado, não automático. Os crons do coletor rodam com ~4 h de atraso do horário agendado (normal do GitHub). Uma coleta perdida em 4/out (22h39 UTC): a YouTube API devolveu 503 em `channels` (`coletar_metadados_canais`, coletor.py:183) e o coletor não tenta de novo, então a coleta inteira caiu. Retry com espera para erro 5xx = melhoria possível no coletor (decisão do Filipe, área `/raiox-dados`).
- **Vercel — Ignored Build Step (19/out/2026):** `test ! -f package.json` no painel do projeto. Branches sem `package.json` (o `main` do Streamlit e PRs feitos a partir dele) não montam prévia, e não sai e-mail de falha. Branches do site montam normal.
- **`FiSeveroo/coletor-youtube` (coletor original da dissertação, `mostPopular` geral BR, CSV no próprio repo, 2x/dia desde mar/2025):** parou de 25/out noite a 27/out manhã (4 coletas perdidas) porque o `ubuntu-latest` virou Ubuntu 26, sem Python 3.8. Corrigido em 27/out/2026 (PR FiSeveroo/coletor-youtube#1, merge `9146ee2`): `ubuntu-24.04`, Python 3.12, `checkout@v5`, `setup-python@v6`. Coleta manual de conferência ok (`0f383b0`).
- **Análises (9/nov/2026):** branch órfão `analises` (só documentos, sem `package.json`, não dispara deploy). `mostpopular-2025-2026/` tem o item A: na lista geral, Esportes e Notícias somem entre as coletas de 23/07/2025 (05h14 e 17h10), dois dias depois da vigência de 21/07; corte em 21/07: Esportes 24,8% → 0,5%, Jogos+Música 35,0% → 74,1% (23,4% e 37,4% são o corte em 01/08). A concentração NÃO aumentou. Itens B e C pendentes.
- **Registro bruto das consultas (9/nov/2026, aprovado pelo Filipe):** branch `feat/registro-consultas`, tabelas `consultas_coleta` e `consultas_coleta_videos` (`sql/consultas_coleta.sql`), fora do export público durante a coleta de 4 a 6 semanas. Aguardando SQL + merge.
- **Registro de erros (17/nov/2026, opção C aprovada pelo Filipe; revisão semanal):** tabela nova `erros_app` (`docs/sql/erros_app.sql`, com GRANTs explícitos; fora do export). Grava só falhas do sistema (`falha`, `resposta_malformada`, `youtube`, `codigo_invalido`, item da Disputa sem classificação, `json_repetido` quando a IA devolve JSON quebrado e a chamada é repetida, erros não tratados do servidor via `src/instrumentation.ts`). Sem dado pessoal. Leitura na aba "Erros" do painel com senha do Termômetro. Código em `src/lib/erros.ts`. Se o volume crescer, escalar para Sentry ou issues automáticas no GitHub.
- **Modelos do Claude (decisão do Filipe em 17/nov/2026, sem teste prévio — "as análises são complementares na parte científica"):** Haiku 4.5 → `claude-haiku-5-5` (Lupa, Disputa, classificação do Dossiê; esforço `low`) e Sonnet 4.6 → `claude-sonnet-5-5` (veredito do Dossiê, Voz da Base; esforço `medium`). Prompts do app.py inalterados (`npm run verificar` confere prompts e o mapa de sucessores). Os modelos novos raciocinam antes de responder: `max_tokens` aumentados, resposta lida pelo primeiro bloco de texto, recusa (`recusa_ia`) e corte (`resposta_truncada`) viram erro registrado. O banco não guarda o modelo de cada análise: a data de corte é 17/11/2026 (análises até 16/11 = Haiku 4.5 / Sonnet 4.6), e os avisos do site dizem isso. Próximo passo possível: saída em formato garantido (structured outputs), que os dois modelos novos aceitam.
- **Contas de pesquisador e projetos (sabatina de 17/nov/2026, tudo aprovado pelo Filipe; publicado em produção em 17/nov/2026, merge `42568f5`; teste logado pendente com o Filipe):** conta opcional (módulos seguem abertos); login por link mágico ou e-mail + senha (mín. 10), e-mails pela Resend (SMTP do Supabase, remetente `@classecreator.com`, DNS na Wix) com modelos trilíngues e links para `/api/auth/confirmar`; configuração dos painéis em `docs/auth/CONFIGURAR-SUPABASE.md`. Tabelas novas (`docs/sql/contas.sql`, fora do export): `projetos`, `projeto_itens` (versão EXATA da análise; aviso + botão para a versão mais nova), `perfis` (projeto ativo), `limites_conta` e `uso_conta` (só o servidor grava). Análises continuam públicas e o corpus NÃO registra quem rodou. Projeto ativo recebe cada análise; "Adicionar ao projeto" na Biblioteca e "Salvar num projeto" no carrinho; mover/copiar entre projetos; notas; link de leitura (mostra notas); XLSX; painel visual (tipologia, linha do tempo, canais). Sobre ganhou a seção 04 "Limites e dependências" (dependências externas conferidas no código, limites de uso e por quê). Senha e apagar conta ficam recolhidos em "Informações da conta". Páginas: `/entrar`, `/conta`, `/projetos`, `/projetos/[id]`, `/p/[token]`, `/privacidade` (responsável: Filipe, pessoa física; contato filipe.leal.severo@gmail.com). Painel interno: abas "Uso" e "Contas" (limite personalizado). Visitas: Vercel Web Analytics (sem cookies). Textos em "você".
- **Lançamento público (17/nov/2026):** varredura sem segredos no código nem no histórico do Git; `sitemap.xml` (páginas fixas + análises canônicas, 3 línguas) e robots.txt apontando para ele, com conta/projetos/link de leitura fora dos buscadores; licenças AGPL-3.0 (código) e CC BY 4.0 (dados). App do Streamlit Cloud apagado pelo Filipe. Search Console: propriedade de domínio `classecreator.com` (TXT na Wix) verificada e sitemap do Raio-X enviado. README do `main` e licenças no PR FiSeveroo/raio-x-classe-creator#5 (merged); página do repositório atualizada; branches já mergeados apagados.
- Convenções: textos só em `messages/*.json` (markdown-lite `**negrito**` renderizado por `src/components/rico.tsx`); consultas ao banco só em `src/lib/corpus.ts`; traduções novas entram em `messages/REVISAO.md`.

**Gravação no banco:**
- **RESET FEITO em 1/out/2026** (pelo Filipe, SQL de `docs/sql/reset-corpus-lancamento.sql`): Lupa, Dossiê, Disputa e Voz zerados; Termômetro (259 snapshots / 130.985 vídeos), `arquivo_bruto` (57.011) e `canais_validados` (6) preservados. IDs não reiniciados. A partir daqui o corpus é REAL — não gravar análises de teste sem combinar.
- **Sem reset no lançamento (decidido pelo Filipe em 17/nov/2026):** o corpus é real desde 1/out/2026 e não será zerado. Qualquer apagamento futuro só com confirmação explícita do Filipe na hora e backup completo antes. `docs/sql/reset-corpus-lancamento.sql` fica só como registro histórico.
- NUNCA tocar nas tabelas do Termômetro a partir do Next.js (são do coletor Python).

**Fase atual = COLETA (decidido pelo Filipe em 1/out/2026):**
- O Raio-X hoje serve para coletar; os números analíticos serão refeitos no futuro. Corrigir erros de cálculo herdados do Streamlit sempre que aparecerem.
- **PROIBIDO classificar em massa os vídeos do Termômetro** (~130 mil "nao_classificado"). A pausa no coletor é proposital: não há verba. Não criar script, rota ou workflow que faça isso, nem reativar a flag do coletor.
- Textos de achados (ex.: "categorias estruturalmente extintas") vêm da dissertação, não do corpus atual — manter. Agenda futura: melhorar o algoritmo de verificação/classificação de canais.

**Backlog de algoritmos/módulos (ajustes futuros, depois do deploy completo — não mexer sem combinar com o Filipe):**
1. **Dossiê ignora a recência das postagens** (relatado pelo Filipe em 1/out/2026): a frequência (`_freq` no app.py, `frequencia()` em `src/lib/dossie/sintomas.ts`) mede só o intervalo entre o vídeo mais antigo e o mais recente da amostra de 50 — nunca compara com a data da análise. Canal parado há 1 ano aparece como ativo, e o prompt do Sonnet não recebe a informação. Ideia: sintoma "dias desde o último vídeo" (+ talvez frequência nos últimos 90 dias) no payload e na tela. Muda prompt validado → decisão metodológica.
2. Melhorar o algoritmo de verificação/classificação de canais (codificação atual não é 100% confiável; ver "Fase atual = COLETA").
3. Refazer os números analíticos quando houver verba e classificação melhor.
4. Conteúdo gerado pela IA (justificativas, leitura final, síntese) aparece em PT também em /en e /es (prompts e corpus em PT, marcado `lang="pt-BR"`). Traduzir = gerar dado novo → decidir antes do lançamento internacional.
5. ~~Exportação semanal pública cortada em 50 mil linhas~~ — **RESOLVIDO em 2/out/2026** (PR FiSeveroo/raio-x-classe-creator#1, merge no `main` em `35a5ef2`). O `exportador_corpus.py` agora publica toda segunda um **GitHub Release** `corpus-AAAA-MM-DD` (todos mantidos; `/releases/latest/download/<arquivo>` = mais recente) com Parquet + CSV.gz de cada tabela, `MANIFEST.md`, `manifest.json` e `SHA256SUMS`. Recorte `id <= max_id`, paginação por id, contagem conferida com `count=exact` e Parquet relido; qualquer divergência derruba o job antes do release. `workflow_dispatch` com `publicar=false` = só artifact (teste). Primeiro release: `corpus-2026-10-02` (131.245 registros; `videos_snapshot` 130.985 = backup de 1/out). `dados-publicos/` congelada com aviso de descontinuada. Texto do Termômetro (aba Exportar) aponta para os Releases. Zenodo com DOI só em marcos (Convergence, lançamento internacional). Esquema das tabelas está escrito no exportador (`ESQUEMAS`): se o schema do banco mudar, atualizar lá (o job falha avisando).
6. **Qualidade da série do Termômetro** (auditoria do `/raiox-dados`, 19/out/2026, só leitura; recorte: coletas 23–292, de 27/mai a 18/out, cruzadas com as 343 execuções do workflow "Coleta Semanal"). Turnos: manhã = cron 08h UTC (janela 08:00–19:59), noite = cron 20h UTC (20:00–07:59); atraso das execuções agendadas: mediana 2,1 h, máx. 11,8 h, nenhum turno trocado.
   - **Lacunas:** 04/out noite (execução falhou em 1 min, run 37240834988: 503 da API em `channels`, sem retry) e 28/mai noite (coleta **28** quebrada: cabeçalho 525, só 1 vídeo gravado; run 26604400742 falhou depois do cabeçalho). Coleta **27** (28/mai manhã) também quebrada (523 no cabeçalho, 1 gravado; execução manual cancelada), mas o turno está coberto por 25 e 26. Nenhuma lacuna veio de execução que não rodou.
   - **Endpoint faltando:** coleta 198 (21/ago manhã) sem a categoria 23 (12 de 13); execução ok, cabeçalho = gravado (500).
   - **Não é falha:** piloto 23–28 só com endpoint geral (as 12 categorias entraram em 29/mai, commit `aa681b4`; protocolo de 13 endpoints começa na coleta 30). Turnos duplicados por execução manual: 28/mai manhã (25, 26, 27) e 25/set noite (269, 270). Id 29 não existe (execução cancelada; turno coberto pela 30). Coleta 232: 513 no cabeçalho, 512 gravados. Categoria 22 varia de 8 a 30 vídeos ao longo da série (normal da API). As 41 execuções de 5 a 26/mai não têm coleta no banco (a série começa no id 23); o motivo não aparece nos dados.
   - **Totais:** protocolo completo (29/mai manhã → 18/out noite) = 1 lacuna em 286 turnos; série inteira = 2 turnos sem coleta válida em 290.
   - **Decidido pelo Filipe em 22/out/2026: NÃO APAGAR.** Coletas quebradas, duplicadas e do piloto ficam no banco como estão; leituras e export devem **marcar**, nunca excluir na fonte. Pendente: onde publicar a observação (MANIFEST do export, calculado pelo exportador via PR; aba do Termômetro com o `/raiox-ux`) e como as leituras tratam as marcadas (`/raiox-metodologia`).

**Backup completo** (feito em 1/out/2026, antes do reset: `Desktop/backup-raiox-2026-10-01/supabase-completo.sql` — pg_dump do schema public, 9 tabelas, estrutura + dados + RLS, contagens conferidas (videos_snapshot 130.985, arquivo_bruto 57.011, canais_validados 6), sha256 b9691a3841d113a5…, fora do Git; feito SEM privilégios — depois de 30/out/2026 o Supabase não dá mais GRANT automático a tabela nova, então ao restaurar rodar `docs/sql/grants-restauracao.sql`, senão a Data API responde "permission denied"):
- Antes de qualquer mudança de schema ou apagamento: novo backup completo, conferido com o Filipe.

**Preservar SEMPRE:**
- URLs de análises canônicas (para links já compartilhados continuarem funcionando)
- Estrutura das tabelas Supabase (não alterar schema)
- Prompts de sistema do Claude (estão validados)

---

## ORGANIZAÇÃO DO TRABALHO EM CHATS (desde 2/out/2026)

Cada área tem um chat próprio, ativado por uma skill do projeto (`.claude/skills/`, versionadas no Git). Este CLAUDE.md é a base comum de todos; a skill acrescenta papel, escopo e regras da área:

| Comando | Área |
|---|---|
| `/raiox-metodologia` | tipologia, prompts, algoritmos (sintomas, qui-quadrado, IPP), classificação de canais |
| `/raiox-dados` | corpus no Supabase, Termômetro/coletor, exportações, backups, leituras do corpus |
| `/raiox-design` | identidade visual, componentes, gráficos, responsividade |
| `/raiox-ux` | fluxos, textos, traduções PT/EN/ES, acessibilidade |
| `/raiox-infra` | Vercel, domínio, variáveis, Turnstile, Git, build, custos |
| `/raiox-pesquisa` | artigos, apresentações, achados, como citar |

Comandos de apoio (19/out/2026, adaptados de `mattpocock/skills`, MIT): `/handoff <área> <tarefa>` grava a passagem de bastão em `.claude/handoffs/` (fora do Git) e devolve uma linha para colar no chat de destino; `/sabatina <plano>` questiona o Filipe em rodadas até todas as decisões ficarem explícitas.

**Trava do `main`:** hook em `.claude/settings.json` + `.claude/hooks/trava-main.js` bloqueia, em qualquer chat, `git push` para o `main` e merge de PR (`gh pr merge`). Mudança no `main` = branch + PR; o merge é do Filipe.

Regra comum: decisão que muda o projeto é registrada AQUI (Estado/Backlog) ou em `messages/REVISAO.md` — é assim que um chat fica sabendo do que o outro decidiu. Tarefa fora da área → indicar o chat certo.

## COMO ME COMUNICAR AO USUÁRIO

- Chame-o de "Filipe" ou "tu" (linguagem gaúcha)
- Direto ao ponto, sem enrolar
- Sem emojis desnecessários na comunicação
- Quando propor mudanças grandes, explicar trade-off honestamente
- Preservar decisões metodológicas — se algo parece "não fazer sentido" mas está no código, provavelmente é decisão consciente da pesquisa
- Perguntar antes de tomar decisão que afeta o corpus público ou dados históricos
