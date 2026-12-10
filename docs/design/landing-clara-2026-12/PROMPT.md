# Prompt: implementar a landing clara do JA Manager e a medição que alimenta o Tower

> Cole este arquivo inteiro numa sessão nova do Claude Code aberta em `JAM.jeito-agape.LANDING`
> (ou diga: "leia e execute `docs/design/landing-clara-2026-12/PROMPT.md`").
> Layout aprovado pelo dono em 09/12/2026.

## Contexto

O dono aprovou um layout novo para a landing de vendas (https://jam.jeitoagape.com.br). Ele foi desenhado
num canvas do Claude, "JA Manager — landing polida (impeccable)" (https://claude.ai/artifact/8TmzEePkRKUVmX3sDMXnQ9,
versão `1796870344-66bc`). A cópia fiel está em `docs/design/landing-clara-2026-12/`; os caminhos
abaixo (`layout-aprovado.dc.html`, `img/`) são relativos a essa pasta:

- `layout-aprovado.dc.html` é o código do canvas. O formato é o `.dc.html` do canvas, não uma página pronta:
  o CSS está dentro de `<helmet><style>`, a página dentro de `<x-dc>`, e o seletor mensal/anual usa
  `{{buracos}}` preenchidos por `renderVals()`, no script do fim. As imagens já apontam para `img/`.
- `img/` contém as 6 imagens do layout, em WebP, capturadas do app **local** com os dados de exemplo
  (nunca de produção):

| Arquivo | Tamanho | Onde aparece |
|---|---|---|
| `hero-partitura-ipad.webp` | 1640×2360 | topo: iPad com a partitura de Lugares Altos de A para B (+2) |
| `hero-cifra-celular.webp` | 1170×2532 | topo: celular no Palco com a cifra em B |
| `recorte-partitura-b.webp` | 1250×376 | cartão "partitura" em `#como` |
| `home-indicadores.webp` | 2236×1000 | `#indicadores`: o painel da coordenação |
| `home-equipe.webp` | 919×830 | `#indicadores`: o cartão Equipe por cima do painel |
| `recorte-agora.webp` | 1088×450 | seção "Seu grupo pronto em 3 passos" |

Leia antes de começar: `CLAUDE.md` deste repo (todas as regras dele valem, sobretudo "a copy é conferida
contra o app"), o `index.html` atual, o `layout-aprovado.dc.html` inteiro e
`../JAM.jeito-agape.VUE/src/data/changelog.js`.

**Regra que manda em tudo:** o layout aprovado define a **aparência**. Os **fatos e o comportamento** vêm
do `index.html` atual: preços, limites dos planos, destinos dos botões, mensagens do WhatsApp, GA4,
JSON-LD e respostas do FAQ. Se os dois divergirem num fato, vale o `index.html` (ou o `changelog.js`).
Anote cada divergência para o resumo final.

## Fase 0 — Preparar

1. Trabalhe na branch `feat/landing-clara`, que já existe e traz esta pasta e o plugin do impeccable ligado
   (`git switch feat/landing-clara`). Se ela não existir, crie a partir de `main`. O `CLAUDE.md` pede PR para
   redesign: nada vai direto para `main`.
2. Faça um inventário curto. Liste o que o layout novo **tira** da página atual (carrossel de 6 telas,
   `#semana`, as linhas de `#recursos`, "Também vem junto", a lista de versões, o tema escuro, Quicksand e
   Source Sans 3) e o que ele **mantém** (planos e seletor, `#obra`, FAQ com 9 perguntas, CTA final, rodapé,
   medição). Mostre ao dono antes de apagar.
3. Confira no `changelog.js` (ou no `PRODUCT.md`) cada afirmação do layout novo. Em especial: o cartão das
   faixas de ensaio (Click, Voz, Bateria, Baixo), "funciona sem internet", "69 versões publicadas desde junho
   de 2026" (recalcule o número) e os indicadores (caixa, cachê e lucro, patrimônio e fornecedores, prontidão
   e equipe). O que não estiver lá não entra: pergunte ao dono.

## Fase 1 — A página

Reescreva o `index.html` com o layout aprovado, mantendo a arquitetura do repo: um arquivo só, sem build,
sem dependências, estilos inline como vieram do canvas e um `<style>` para o que inline não faz (hover,
foco, media queries, FAQ, as classes `.btn`, `.sol`, `.mao`, `.confianca`, `.bento`, `.indicadores`).

- **Seções, nesta ordem:** menu → topo (`#topo`) → `#como` (os 4 cartões) → `#indicadores` → "Seu grupo
  pronto em 3 passos" (dê o id `passos`) → faixa "Sobre o app" → `#planos` → `#obra` → `#perguntas` → CTA
  final → rodapé.
- **Fontes:** Volkhov 700 (normal e itálico) nos títulos, Poppins 400/500/600/700 no texto, Caveat 600/700 só
  nas notas à mão. Use um `<link>` do Google Fonts com `display=swap`. Saem Quicksand e Source Sans 3.
- **Cores:** as do canvas. Tinta `#1E1726`, texto `#5A5462`, apoio `#6E6878`, rosa `#E11D48` (`#BE123C` e
  `#9F1239` nos hovers), amarelo `#FFD166` (o grifo `.sol`, a estrela, o selo "Recomendado"), rosa claro
  `#FDECEF`, lilás `#F4F1FF` e bordas `#EEE8EC`/`#E4DDEB`. Pode juntar em variáveis CSS no `:root`.
- **O que o polimento já resolveu e não pode voltar:**
  - sombras suaves nos botões, sem sombra dura;
  - "ocasião" do título em rosa e itálico;
  - indicadores numa folha só, com linhas finas e títulos em Volkhov, sem caixinhas de ícone (use `subgrid`
    para os textos começarem na mesma altura);
  - faixa "Sobre o app" sem fundos coloridos, com divisórias de 1 px;
  - ícones com traço 2;
  - foco visível em rosa, seleção amarela, `prefers-reduced-motion`;
  - alvos de toque de 44 px no menu;
  - preços com `tabular-nums`.
- **Menu:** mantenha o comportamento do atual. Fica preso no topo e marca a seção em que o visitante está.
  No celular, o hambúrguer em `<details>` continua, agora no visual claro.
- **Notas à mão** (`.mao`, "tudo na mesma tela!" etc.): decorativas, com `aria-hidden="true"`, e escondidas
  abaixo de 900 px (`.so-largo`), como no canvas.
- **Imagens:** copie as de `img/` para `assets/img/telas/`, sempre com `width`/`height` e com o `alt` do canvas.
  Só as duas do topo carregam na hora (a do iPad com `fetchpriority="high"`); as outras com `loading="lazy"`.
  A pasta `docs/` não vai para o site.
- **Seletor mensal/anual:** traduza o `renderVals()` do canvas para o mecanismo que o `index.html` já tem
  (`data-tpl`, `data-t-*`, `data-acao`, tabelas `BASE`/`VARIANTES`). Preços: R$ 19/49/199 por mês, e no anual
  R$ 190/490/1.990.
- **Botões (tirados do `index.html` atual, que segue a nota "Until the Tower's V2" do `CLAUDE.md`):**
  - todo "Testar…" (menu, topo, os 3 planos, CTA final, rodapé) abre o WhatsApp numa aba nova, com a mensagem
    que diz a origem e, nos planos, o plano e o ciclo (`ctaCantor`/`ctaBanda`/`ctaIgreja`);
  - "Negocie conosco" e "Tirar uma dúvida no WhatsApp" vão para o WhatsApp;
  - "Entrar" e a linha "Convidado" vão para `https://app.jeitoagape.com.br/#/login`;
  - "Conhecer o Jeito Ágape" vai para `https://jeitoagape.com.br`;
  - o e-mail é `contato@jeitoagape.com.br`.

  No canvas, `#testar`, `#whatsapp`, `#entrar`, `#email` e `#jeitoagape` são só marcadores de lugar.
- **`data-cta` e `data-plano`:** use só as chaves que já existem, porque o Tower traduz cada uma no
  `/funnel` (`landingButtonLabel`, `landingPlanLabel`):
  - `menu`: "Testar grátis" do menu;
  - `hero`: botão do topo;
  - `planos`: os 3 planos, com `data-plano` `cantor|banda|igreja`, e "Negocie conosco", com `data-plano="negociar"`;
  - `comecar`: os dois botões do CTA final;
  - `rodape`: os botões do rodapé.

  Chave nova só junto com a Fase 4.
- **FAQ:** as 9 perguntas do canvas já têm o texto atual do teste pelo WhatsApp. Confira cada resposta com o
  `index.html` e atualize o `FAQPage` do JSON-LD junto: os dois precisam bater.
- **Título do topo:** "Seus músicos prontos para qualquer ocasião." Atualize junto o `og-cover.png`
  (1200×630, título novo e a imagem do iPad; veja no `git log` desse arquivo como o atual foi feito), o
  `description`/`og:description` se citarem o título antigo, e o `llms.txt`. Pergunte ao dono antes de trocar o
  `<title>` da aba, que hoje é "JA Manager — repertório, escala, ensaio e telão num app só".
- **Manter em dia** (lista do `CLAUDE.md`): "Página atualizada em…" no rodapé, `softwareVersion`/`dateModified` no
  JSON-LD, `lastmod` no `sitemap.xml` e a linha de versão do `llms.txt`.

## Fase 2 — Conferir a página

- Suba com `python3 -m http.server 4321` e confira em 1440, 1000 e 390 px:
  - nada rola de lado;
  - o console está limpo;
  - o seletor, o FAQ, o menu do celular e cada botão funcionam (destino, aba nova, texto da mensagem).
- Rode o impeccable, que já está ligado neste repo: `/impeccable polish` no `index.html` e depois o detector
  (`impeccable detect --json index.html`). Exceção conhecida e aceita pelo dono: o itálico serifado em "ocasião".
- Contraste de texto ≥ 4,5:1 e ícones em SVG inline, sem glifos.

## Fase 3 — Medição (GA4, o mesmo Google Analytics que o Firebase usa)

**Onde ficam os dados.** A landing já manda eventos para a propriedade GA4 "JA Manager (produto)" (id
`564510832`, medição `G-NLW4TTCM7G`), na conta do Analytics "Default Account for Firebase". O Tower importa
esses eventos de hora em hora para o cartão **Landing** em `/funnel?product=jam` e para o resumo das 20h. O
`.claude/rules/ga4.md` do repo `control-tower` explica como.

**Não instale o SDK do Firebase:** o `gtag` já é o caminho do GA4 na web. Também não mexa na configuração
atual: sem Google Signals, sem personalização de anúncios, nenhum dado pessoal em parâmetro.

**Mantenha exatamente como está**, porque o funil do Tower depende disso:
- os eventos `page_view`, `ver_planos` (uma vez por página), `ver_preco_anual`, `whatsapp_click` e `signup_click`;
- os parâmetros `cta_location` e `plano`;
- o ouvinte de clique único.

**Acrescente** o que ajuda a aprender com a página nova:

1. **`landing_versao`** em todo evento, com o valor `clara-2026-12`. Use `gtag('set', { landing_versao: … })`
   antes do `config`, mas confirme na documentação do gtag que ele vale para todos os eventos. Os eventos de
   antes não têm esse campo, então "antiga × clara" sai de graça, e testes A/B futuros usam o mesmo campo.
2. **`ver_secao`**, com o parâmetro `secao` = `como|indicadores|passos|planos|obra|perguntas|final`. Dispara uma
   vez por seção por página, quando 40% dela aparece. Use o `IntersectionObserver` que já mede `ver_planos`.
   Mostra até onde as pessoas leem.
3. **`abrir_pergunta`**, com o parâmetro `pergunta` = uma chave curta por pergunta (`sete-dias`, `cartao`,
   `convidado`, `parar-de-pagar`, `catolico-evangelico`, `cadastrar-musicas`, `sem-internet`,
   `dados-separados`, `quem-faz`). Dispara ao abrir um `<details>`. Mostra as objeções de quem está quase
   decidindo.

Todos passam pela mesma função `medir()` e vão para `gtag` e `dataLayer`, como os de hoje. Teste no console
(`dataLayer`) e no **DebugView** do GA4 (com `debug_mode` só no local). Cada evento deve sair uma vez, com os
parâmetros certos.

**Passos do dono no GA4** (Administrador › Definições personalizadas › Criar dimensão, escopo **Evento**). Ponha
isso no resumo final, porque é manual:
- `landing_versao` → "Versão da landing"
- `secao` → "Seção vista"
- `pergunta` → "Pergunta aberta"

Sem isso, a API do GA4 recusa o relatório do Tower que pedir essas dimensões. Os eventos-chave continuam
`signup_click` e `whatsapp_click`.

**Para o dono aprender:** escreva `docs/medicao.md`, curto e em português, com:
- a tabela de eventos e parâmetros;
- a pergunta que cada um responde (ex.: "muita gente vê `#planos` e pouca clica: o problema está nos planos,
  não no topo");
- onde ver cada um, no Tower `/funnel` e no GA4 (Relatórios › Eventos; Explorar › Funil);
- o cuidado com números pequenos: não tirar conclusão com menos de ~100 visitas por versão.

Atualize também a seção "Medição, SEO e GEO" do `CLAUDE.md`.

## Fase 4 — No Tower (outra sessão, no repo `control-tower`)

Não faça nesta sessão. No resumo final, entregue ao dono este bloco para colar numa sessão do Tower:

> Lote de GA4 da landing clara do JAM. A landing passou a mandar `landing_versao` em todo evento e dois
> eventos novos: `ver_secao` (com `secao`) e `abrir_pergunta` (com `pergunta`). As 3 dimensões estão
> registradas na propriedade `564510832`.
>
> Proponha um plano em `docs/PLAN-…`, como os lotes GA1 e GA2, e só implemente depois do meu OK. O plano deve
> cobrir:
> 1. importar os eventos novos e a versão (`LANDING_EVENTS` e as tabelas `ga4_*`, com a regra de trocar os
>    dias inteiros);
> 2. no cartão Landing do `/funnel`:
>    - "Até onde leram": as seções em ordem, com a queda entre elas;
>    - "Perguntas abertas": ranking;
>    - comparar por `landing_versao`, com "(sem versão)" = página antiga;
> 3. rótulos só por tabela própria, com `Object.hasOwn` e "Outros" após 8 linhas, como manda o `ga4.md`,
>    porque o visitante pode mandar qualquer texto;
> 4. os testes do `test:ga4`.
>
> Siga `.claude/rules/ga4.md`.

## Fase 5 — Commit, PR e depois do merge

- Commits pequenos e por assunto: página, imagens, medição, documentação, `CLAUDE.md`. Use o padrão de
  mensagem do `git log` deste repo. A branch já tem dois commits (o plugin do impeccable e esta pasta), que
  vão no mesmo PR.
- Abra o PR com:
  - capturas em 1440 e 390 px;
  - a lista do que saiu da página;
  - as divergências achadas na Fase 0;
  - os passos manuais do GA4.

  **Não faça o merge**: o dono revisa e faz o merge.
- Depois do merge e do deploy do Pages, confira o site no ar e veja no **Tempo real** do GA4 se os eventos
  chegam com `landing_versao = clara-2026-12`.

## Resumo final (o que me devolver)

- O link do PR.
- O que saiu e o que mudou de texto.
- As afirmações que não deu para confirmar no app.
- Os passos manuais do GA4.
- O bloco da Fase 4 pronto para colar.
- Qualquer decisão que ficou para o dono.
