# JA Manager — Landing Page

Página de vendas (estática, single-file) do **JA Manager**, o app de repertório, escala, ensaio e telão feito pelo Ministério **Jeito Ágape**. A assinatura sustenta o app e a obra do grupo.

> **Stack:** HTML + CSS + JS puro, sem build e sem dependências: um `index.html` com um `<style>` no `<head>` e um `<script>` no fim. Fontes do Google Fonts: **Volkhov** 700 (títulos; o "ocasião" do topo em itálico), **Poppins** (texto) e **Caveat** (só as notas à mão, decorativas).
>
> **Layout (landing clara, 2026-12):** fundo branco, tinta `#1E1726`, um acento rosa `#E11D48` (o do app) e amarelo `#FFD166` nos grifos. Veio do layout aprovado pelo dono em 09/12 (`docs/design/landing-clara-2026-12/`). Ordem: menu fixo → topo ("Seus músicos prontos para qualquer ocasião.") → `#como` (cifra e partitura, escala, faixas, palco e telão) → `#indicadores` (o painel da coordenação) → `#passos` (3 passos) → faixa "Sobre o app" → `#planos` (seletor mensal/anual) → `#obra` → `#perguntas` (9 perguntas, repetidas no JSON-LD) → CTA final → rodapé.
>
> **Textos:** toda funcionalidade citada existe no app hoje; a fonte é o `changelog.js` do VUE e o `PRODUCT.md`. O que **não** está na página porque não existe: "Health Score", transposição que a equipe inteira acompanha (Palco sincronizado, planejado), número de clientes e depoimentos.

## Pré-visualizar localmente

```bash
python3 -m http.server 4321   # abra http://localhost:4321
```

## Estrutura

```
JAM.jeito-agape.LANDING/
├── index.html          # a página inteira (estilos + scripts inline)
├── assets/             # favicon, og-cover.png, img/telas (capturas do app), img/obra
├── llms.txt, robots.txt, sitemap.xml, CNAME
└── docs/               # não vai para o site: layout aprovado e medição (docs/medicao.md)
```

## Deploy (GitHub Pages)

No ar em **https://jam.jeitoagape.com.br**. Cada push na `main` publica sozinho (`.github/workflows/pages.yml`). O DNS fica no Cloudflare: registro `CNAME jam → ja-music.github.io`, só DNS (nuvem cinza).

## O que editar com frequência

- **Botões:** enquanto o cadastro do Control Tower estiver fechado, todo "Testar" abre o WhatsApp (31) 99126-7983 numa aba nova, com uma mensagem que diz de onde veio (nos planos, o plano e o ciclo). "Entrar" e "Já tenho convite: entrar" levam ao login do app (`app.jeitoagape.com.br/#/login`).
- **Preços/planos:** seção `#planos`. Cantor R$ 19, Banda R$ 49, Igreja / Grupo musical R$ 199 por mês; anual = 10× (2 meses grátis). Ao mudar, atualize também o `BASE`/`VARIANTES` do script e o JSON-LD `offers` no `<head>`.
- **Medição:** GA4 com eventos próprios do funil; a tabela e onde ver cada um estão em [`docs/medicao.md`](docs/medicao.md).
- **Imagem de compartilhamento:** `assets/og-cover.png` (1200×630). É o que aparece no WhatsApp quando o link é enviado; refaça se o título do topo ou a imagem do iPad mudarem.
- **A cada versão do app:** "Página atualizada em" no rodapé, `softwareVersion`/`dateModified` no JSON-LD, `lastmod` no `sitemap.xml`, a linha de versão do `llms.txt` e a contagem "N versões publicadas" na faixa "Sobre o app".
