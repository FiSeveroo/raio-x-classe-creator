# Revisão de textos — Fase 1

Fonte do PT: texto integral do `app.py` (a planilha corta textos longos na primeira linha).
Fonte do EN/ES: `TEXTOS_RAIOX_PARA_TRADUZIR.xlsx` **quando o texto existe lá**. O resto foi traduzido pelo Claude e precisa de revisão antes do lançamento internacional.

## Traduções escritas pelo Claude (revisar EN e ES)

| Onde | Chaves |
|---|---|
| `messages/*.json` | `Meta.descricao` |
| | `Home.heroTexto`, `Home.contadores.*`, `Home.modulosTexto`, `Home.quandoUsar`, `Home.abrirModulo` |
| | `Home.metodologiaTexto`, `Home.eixoAPergunta`, `Home.eixoBPergunta`, `Home.categorias` |
| | `Home.bibliotecaTexto`, `Home.bibliotecaCard*`, `Home.bibliotecaSnapshot*`, `Home.bibliotecaBotao` |
| | `Home.agendaTexto`, `Home.agendaPergunta/Hipotese/Metodo`, `Home.concluidasTexto`, `Home.citarTexto`, `Home.copiar/copiado` |
| | `Modulos.*` — descrição dos 5 módulos (inteiro) |
| | `Agenda` — as 10 pesquisas sugeridas (inteiro) |
| | `Concluidas` — resumo e achados da dissertação |
| | `Faq[].resposta` — a planilha só tinha a primeira linha de cada resposta |
| | `Sobre.observatorioTexto` — não estava na planilha |
| | `Biblioteca.texto`, `Biblioteca.*.legenda` (parte), `Biblioteca.colunas.*`, `Biblioteca.analiseVideo`, `Biblioteca.historicoTitulo`, `Biblioteca.atual`, `Biblioteca.verNoYoutube`, `Biblioteca.naoEncontrada` |
| | `Comum.*` (textos novos: "sem dados", aviso de banco, rodapé, 404) |
| | Texto "Por que coletamos centenas de vídeos e não 50?" (metodologia do Termômetro) — reescrito em 9/nov/2026: saiu "exclui sistematicamente", entraram números da análise retrospectiva (PT também é novo) |
| | `Termometro.exportarPublico`, `Termometro.exportarPublicoLink` — reescritos em 2/out/2026: exportação pública saiu de `dados-publicos/` para GitHub Releases (PT também é novo) |
| `src/lib/tipologia.ts` | `nome.en/es` e `definicao.en/es` das 20 categorias — **metodologicamente sensível**, vale revisão de quem conhece a dissertação |

Termos técnicos mantidos no original: endpoint, trending, snapshot, Shorts, `mostPopular`, códigos da tipologia (`entretenimento_roteirizado` etc.).

## Decisões de texto para confirmar

1. **"Observatório" não traduzido.** A planilha traduz para "Classe Creator Observatory" / "Observatorio Classe Creator", mas o CLAUDE.md (princípio 8) e o próprio índice da planilha dizem para manter a marca. Segui o princípio: "Observatório Classe Creator" em todos os idiomas.
2. **Privacidade (PT) — reCAPTCHA → Cloudflare Turnstile.** O texto do Streamlit ainda cita reCAPTCHA/Google, mas o app usa Turnstile desde a troca. Corrigi no PT (a planilha já trazia Turnstile em EN/ES).
3. **Termômetro: resolvido.** Coleta 2x/dia (confirmado pelo Filipe e nos workflows); texto corrigido nos 3 idiomas.
4. **Nomes dos módulos em EN/ES** seguem a planilha: The Magnifier, Trending Thermometer, Narrative Dispute, Channel Dossier, Voice of the Base / La Lupa, Termómetro del En Alta, Disputa de Narrativa, Dossier del Canal, Voz de la Base.
5. **Justificativas do Claude** (vindas do banco) aparecem sempre em PT, marcadas com `lang="pt-BR"`, em qualquer idioma da interface. Traduzir isso seria gerar dado novo — fora do escopo.

## Lupa (Fase 2) — 1/out/2026

Traduções escritas pelo Claude (revisar EN/ES): `Lupa.intro` (a planilha corta na primeira linha), `Lupa.sessao`, `Lupa.restantes`, `Lupa.existenteRotulo/existenteTexto`, `Lupa.avisoCusto`, `Lupa.erros.*` (exceto `url_invalida`), `Analise.nova`, `Analise.short/longo`, `Analise.eixoA/eixoB`, `Analise.novaAnaliseLupa`. O resto de `Lupa` e `Analise` vem da planilha.

Comportamentos herdados do Streamlit, mantidos de propósito (mudar = decisão metodológica do Filipe):
1. **URL "solta" vira ID**: a regra de extração lê 11 caracteres depois de qualquer "/" como ID (ex.: `classecreator.com` → "classecreat"). O usuário vê "vídeo não encontrado" e nenhum slot é gasto, mas uma consulta (1 unidade de cota) vai ao YouTube.
2. **Exemplo de âncora com justificativa nula** descarta TODOS os exemplos dinâmicos do prompt (no Python, `None[:80]` gera erro engolido em silêncio). Hoje `canais_validados` está vazia, então não há efeito prático.
3. **Âncora validada** devolve sempre `tipo_conteudo = "outros"` quando o canal validado não tem conteúdo definido.

Diferenças deliberadas em relação ao Streamlit:
- Sem cache SQLite local (era efêmero); o corpus do Supabase é o cache.
- **Atualizar consome o peso da versão (1, 2, 4, 8…)**, como a interface do Streamlit anunciava; lá a Lupa descontava sempre 1. Confirmar com o Filipe.
- Limite por sessão guardado num cookie de sessão (sem dado pessoal); no Streamlit, recarregar a página zerava o contador.
- Se a gravação no banco falha, a análise não é exibida (o resultado vive numa URL do corpus). No Streamlit, a falha de gravação era silenciosa.
- Turnstile ainda não ativo (Fase 3).

## Dossiê, Termômetro, Disputa e Voz da Base (Fase 2) — 1/out/2026

Traduções escritas pelo Claude (revisar EN/ES): tudo em `Dossie`, `DossieResultado`, `Termometro`, `Disputa`, `DisputaResultado`, `Voz` e `VozResultado` que não está nas abas da planilha (a planilha só tem a primeira linha dos textos longos e não tem os textos novos da interface). Os nomes das 6 dimensões da Voz em EN/ES (`Voz.dimensoes.*`: "Audience-as-boss", "Invisible fan labor"…) são **metodologicamente sensíveis**.

Prompts: `npm run verificar` confere, caractere por caractere, os prompts de Lupa, Dossiê (3 chamadas), Disputa e Voz da Base contra o `app.py`, além do modelo e do max_tokens de cada chamada.

### Diferenças deliberadas (confirmar)
- **Slot só é descontado quando a análise é gravada** (Dossiê, Disputa, Voz). No Streamlit, o slot era gasto antes do pipeline, mesmo se falhasse.
- **Termômetro e linha de base da Disputa usam o corpus inteiro.** O `db.py` pedia `limit(5000)`, mas o Supabase devolve no máximo 1.000 linhas por consulta: o Streamlit enxergava só os ~2 últimos snapshots na série temporal, nos canais, na exportação e na linha de base da Disputa.
- **Só vídeos classificados entram nas composições.** Com a classificação pausada no coletor, 249 de ~130 mil vídeos do Termômetro estão classificados (snapshots 23–28). No Streamlit, `nao_classificado` entrava no denominador da linha de base da Disputa.
- **Qui-quadrado da Disputa:** a regra "mínimo 10 coletas" conta só coletas com vídeos classificados (hoje 6 → leitura preliminar). O Streamlit contava todas (99+) e rodava o teste sobre a base quebrada.
- **Disputa — falha de classificação:** item que falha é tentado de novo uma vez; se ainda falhar, vira "outros" com a justificativa "Falha na classificação automática" (como no Python). Se TODOS falharem, nada é gravado (o Python gravaria 50 "outros").
- **Disputa — classificações em paralelo (8 por vez):** mesmo prompt e mesmo resultado; ~20 s em vez de ~2 min.
- **Voz — conferência do IPP:** o índice exibido continua sendo o valor que o modelo informa (como no Streamlit); abaixo dele aparece a contagem conferível (comentários marcados como público-patrão / total).
- **Voz — notas éticas visíveis** na página do módulo (no Streamlit ficavam num expansor fechado).

### Comportamentos herdados, mantidos de propósito
- Disputa: as prevalências de referência para "ausências relevantes" são as da dissertação (fixas, n=1.049), não o corpus vivo; P(ausência) usa sempre amostra de 50.
- Disputa: os termos sugeridos ficam em português nos 3 idiomas (a busca é no YouTube BR, `relevanceLanguage=pt`).
- Voz: a calibração do IPP por percentis usa TODAS as análises gravadas, inclusive versões não canônicas (`buscar_distribuicao_ipps` não filtra).
- Voz: o JSON de comentários guarda o nome público do autor (`@autor`), como no Streamlit, e a tela mostra.
- Voz: o YouTube hoje devolve o autor já com "@" (handle), então o prompt (idêntico ao Python) mostra "@@nome" ao Sonnet. Inofensivo, mas é um ajuste de prompt a decidir. Na tela, o "@" duplicado é removido.

## Fase 3 — Turnstile e carrinho da sessão

**Turnstile:** widget no formulário dos 4 módulos pagos; o token é validado no servidor (siteverify) e vira um cookie assinado de 24 h (o Streamlit guardava 24 h no localStorage). As ações do servidor recusam sem o cookie, antes de gastar qualquer API. Textos novos: `Comum.verificando`, `Comum.verificacaoFalhou`, `*.erros.verificacao` (revisar EN/ES). Em `next dev` usam-se as chaves de teste da Cloudflare (`.env.development.local`); as reais só funcionam nos domínios cadastrados no painel do Turnstile — **cadastrar o domínio da Vercel e o raiox.classecreator.com no widget**.

**Carrinho (“Sua sessão”, `/sessao`):** análises novas entram sozinhas; as do corpus, pelo botão. Guarda só referências no sessionStorage (some ao fechar a aba, como a sessão do Streamlit). A planilha é montada no servidor a partir do corpus, uma aba por módulo, com os nomes de coluna do Streamlit. Correções: o Streamlit lia chaves que não existiam e exportava vazio/0 em inscritos e data de publicação (Lupa), `video_id` e visualizações (Disputa), total de vídeos e sintomas (Dossiê) e IPP (Voz) — agora saem os valores reais. `data_analise` passou a ser a data da análise no corpus (era a hora da exportação). Colunas novas: `versao`, `id_analise`, `link`, justificativa na Disputa, síntese e contradição completas. Textos novos: `Sessao.*` (revisar EN/ES).

### Respostas do Filipe (1/out/2026)
- Linha de base corrigida (corpus inteiro, só classificados): OK. O Raio-X está em fase de COLETA; os números serão refeitos depois.
- Classificação do Termômetro pausada de propósito (sem verba para 130 mil vídeos). **Proibido rodar.**
- Texto das "categorias estruturalmente extintas" vem da dissertação e fica. A divergência com o corpus atual entra na agenda de melhorar a verificação/classificação de canais.
- Diferenças deliberadas (slot só no sucesso, nova tentativa na Disputa, nada gravado se tudo falhar): aprovadas.
- "@@nome" no prompt da Voz: ciente; fica como está por enquanto.
- Traduções EN/ES: revisão numa rodada própria.

## Termômetro — texto do mostPopular e `categoria_coleta` (10/nov/2026)

Pedido do Filipe (só texto). PT dele; EN e ES traduzidos pelo Claude — revisar.
- `termometro` (parágrafo "Por que coletamos centenas de vídeos"): número antigo (74% Jogos+Música, mai–jul/2026, dados do Supabase) trocado pela série do coletor v1 (`coletor-youtube`, commit `a41bdf0`, 1.218 coletas de 05/03/2025 a 08/11/2026, corte em 21/07/2025): ~79% das aparições nas categorias dos três charts (Música, Filmes, Jogos) desde 23/07/2025, contra 37% antes; Esportes 25% → 0,5%; Notícias 2,5% → 0,1%.
- `termometro` (parágrafo "A solução") e `endpointsLegenda`: `categoria_coleta` registra só a **primeira** lista em que o vídeo apareceu (dedup com a geral processada primeiro), não todas.

## Resposta malformada do Claude: uma nova tentativa (17/nov/2026)

Diferença deliberada em relação ao app.py: quando a resposta não é JSON válido (ex.: aspa sem escape na síntese da Voz da Base), Lupa, Dossiê, Disputa e Voz repetem a MESMA chamada uma vez antes de mostrar o erro (`chamarClaudeJson` em `src/lib/llm.ts`). Prompt, modelo e payload não mudam; custo extra só quando a primeira resposta vem quebrada.

## Troca de modelos — Haiku 5.5 e Sonnet 5.5 (17/nov/2026)

Decisão do Filipe, sem teste prévio. Textos alterados nas três línguas (EN/ES traduzidos pelo Claude):
- avisos do Dossiê, da Disputa e da Voz: "Claude Sonnet/Haiku (4.x até 16/11/2026; 5.5 a partir de 17/11/2026)", porque o banco não guarda o modelo de cada análise;
- "Sobre o modelo" da Voz: sem número de versão; mensagem de progresso da Voz: Sonnet 5.5;
- erros novos nos quatro módulos: `recusa_ia` e `resposta_truncada`.

## Voz da Base — número dos comentários e ordenação (17/nov/2026)

Pedido do Filipe. Cada comentário mostra o número que o Sonnet recebeu (#1 a #100, ordem de relevância do YouTube na coleta), que a síntese cita. Novo seletor "Ordenar" (número / mais curtidos / menos curtidos); o CSV ganha a coluna `numero`. Diferença deliberada do Streamlit: a lista mostra todos os comentários (antes, 50), senão os citados acima de #50 não apareciam. EN/ES dos rótulos traduzidos pelo Claude — revisar.

## Contas, projetos e Sobre "Limites e dependências" (17/nov/2026)

Textos novos escritos pelo Claude a partir da sabatina com o Filipe (PT em "você"; EN e ES traduzidos — revisar): namespaces `Limite`, `Entrar`, `Conta`, `Projetos`, `PaginaPrivacidade`, chaves novas em `Nav` e `Termometro` (abas Uso e Contas), e a seção 04 do Sobre (`Sobre.limites*`, `Sobre.dependencias`). A lista de dependências foi conferida no código em 17/nov/2026 (fontes locais; navegador só carrega o próprio site, o Turnstile nas páginas com verificação e o Web Analytics no próprio domínio). Ao trocar de serviço, atualizar `Sobre.dependencias` e `PaginaPrivacidade.onde`.

## Textos desatualizados apontados pela fonte técnica do artigo (26/nov/2026)

Correções pedidas pelo Filipe (EN e ES traduzidos pelo Claude, para revisar):
- Voz, `intro`: "Claude Sonnet 4.6" passou a "Claude Sonnet 5.5 (até 16/11/2026, Sonnet 4.6)". Em EN e ES, "Sobre o modelo" ficou sem o número da versão, como já estava em PT.
- Home, FAQ do corpus e bloco Privacidade: diziam que o site não coleta e-mail de ninguém, o que ficou falso com as contas. Agora dizem que quem usa sem conta não deixa dado pessoal e que quem tem conta fornece só o e-mail, usado só para entrar e fora do corpus, o que bate com `PaginaPrivacidade`.
- Home, FAQ "Posso usar os resultados na minha pesquisa?": dizia que o corpus é exportado "em CSV no repositório de dados abertos"; agora diz que sai toda segunda-feira como release no GitHub, em Parquet e CSV, com licença CC BY 4.0 (mesma informação de `Termometro.exportarPublico`).
