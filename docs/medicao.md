# Medição da landing

A página manda eventos para a propriedade GA4 **"JA Manager (produto)"** (id `564510832`, medição `G-NLW4TTCM7G`), na conta "Default Account for Firebase". O Tower importa esses eventos de hora em hora para o cartão **Landing** em `/funnel?product=jam` e para o resumo das 20h.

Todo evento próprio passa pela função `medir()` no fim do `index.html`, que manda para o `gtag` e para o `dataLayer`.

## Eventos

| Evento | Quando sai | Parâmetros | A pergunta que responde |
|---|---|---|---|
| `page_view` | ao abrir a página (automático do GA4) | — | Quantas pessoas chegaram? |
| `ver_secao` | uma vez por seção por página, quando 40% dela aparece | `secao` = `como`, `indicadores`, `passos`, `planos`, `obra`, `perguntas`, `final` | Até onde as pessoas leem? Se muita gente vê `como` e pouca chega a `planos`, o meio da página está perdendo gente. |
| `ver_planos` | uma vez por página, quando os planos aparecem | — | Quantos viram os preços? Muita gente vê `#planos` e pouca clica: o problema está nos planos, não no topo. |
| `ver_preco_anual` | a cada toque em "Anual" | — | O preço anual interessa? |
| `abrir_pergunta` | ao abrir uma pergunta, uma vez por pergunta por página | `pergunta` = `sete-dias`, `cartao`, `convidado`, `parar-de-pagar`, `catolico-evangelico`, `cadastrar-musicas`, `sem-internet`, `dados-separados`, `quem-faz` | Quais são as dúvidas de quem está quase decidindo? A pergunta mais aberta pede uma resposta mais visível na página. |
| `signup_click` | toque num "Testar por 7 dias", que leva ao cadastro do Tower (evento-chave) | `cta_location` = `menu`, `hero`, `planos`, `comecar`, `rodape`; `plano` = `cantor`, `banda`, `igreja` (só nos planos); `link_url` sem a origem | Quantos foram para o cadastro, e a partir de qual botão? |
| `whatsapp_click` | toque num botão que abre o WhatsApp (evento-chave) | os mesmos de `signup_click` | Desde 12/12/2026 nenhum botão vai ao WhatsApp (os contatos são por e-mail): o evento fica para não quebrar o Tower, que o importa. |

Todo evento da tabela, menos o `page_view`, leva também **`landing_versao`** = `clara-2026-12`. Os eventos da página antiga não têm esse campo, então "antiga × clara" é "(sem versão)" × `clara-2026-12`. Um teste A/B futuro usa o mesmo campo, com outro valor.

## A Meta e o Google Ads

Ligados pelo `window.JAM_ANALYTICS` do `<head>`: `meta` (o id do pixel), `gads` (o `AW-…` da conta) e `gadsConversao` (o `send_to` da conversão "Ir para o cadastro", `AW-…/rótulo`). Vazios, nada carrega. Desde 12/12, o `meta` é o pixel **JA Manager** (`1022595710325132`), do portfólio "JA Manager" da Meta; o `gads` é a conta **JA Manager** do Google Ads (`735-567-7800`, sob o MCC "IDC Studio"), e o `gadsConversao` a sua ação "Ir para o cadastro" (categoria "Iniciar finalização de compra", contagem "Uma", valor 0, conversões otimizadas desligadas), desde 12/12 pelo JV9 do Tower.

| Onde | Evento | Quando sai |
|---|---|---|
| Pixel da Meta | `PageView` | ao abrir a página |
| Pixel da Meta | `ViewContent` (`content_name: planos`) | junto com o `ver_planos` |
| Pixel da Meta | `InitiateCheckout` (`content_name`: o plano ou "(sem plano)") | junto com o `signup_click` |
| Google Ads | `conversion` (`send_to` = `gadsConversao`) | junto com o `signup_click` (JV-1 a do plano do Tower: o Google conta o clique em "Testar"; o teste e a venda por campanha ficam no `/campaigns` do Tower) |

A personalização de anúncios do Google é negada antes de qualquer `config` ou `event` (`gtag('consent', 'default', { ad_personalization: 'denied' })`), e o `config` da conta leva `allow_ad_personalization_signals: false`. O teste iniciado e a primeira venda chegam à Meta pelo servidor do Tower (Conversions API), não por esta página.

**A origem vai junto para o cadastro.** No clique num "Testar", o link ganha as `utm_*`, o `fbclid` e o `gclid` da URL com que a pessoa chegou, e o `fbp` (o cookie `_fbp` do pixel, que o Tower não consegue ler no domínio dele). O Tower guarda isso com o cadastro e põe o teste e a venda na campanha certa. Abrir o link em outra aba (botão do meio, menu do link, toque longo) também leva a origem. Quem volta depois sem a campanha na URL chega sem origem.

## Dois cuidados ao comparar com a página antiga

1. **O `page_view` e os eventos automáticos (`scroll`, `user_engagement`) não levam `landing_versao`.** A tag do Google desta propriedade ignora o `gtag('set')` e os parâmetros do `gtag('config')` da página: dispara o `page_view` sozinha e só manda o que vai dentro de cada evento. É a opção "Support gtag('config') initialization events", desmarcada (Administrador › Fluxos de dados › o fluxo da landing › Configurar definições da tag). Por isso a versão vai dentro de cada evento, pela `medir()`. Para as visitas, compare por data: a página clara entrou no ar em 10/12/2026. Se o dono marcar essa opção, o `gtag('set')` que já está no `<head>` passa a valer também para o `page_view`.
2. **O `ver_planos` mudou de regra.** Na página antiga, ele saía quando 35% da área da seção aparecia; no celular, a seção de planos é mais alta que a tela e isso quase nunca acontecia. Agora a conta é sobre o que cabe na tela: 35% da seção, ou 35% da tela quando a seção é maior que ela. Então o passo "viu os preços" sobe no celular, e a comparação desse passo entre as duas páginas não é justa.

## Onde ver

- **Tower:** cartão Landing em `/funnel?product=jam`. Os eventos novos (`ver_secao`, `abrir_pergunta`) e a comparação por versão entram no cartão com o lote de GA4 da landing clara, no repo `control-tower`.
- **GA4, agora:** Relatórios › Tempo real (os eventos dos últimos 30 minutos, com os parâmetros).
- **GA4, por evento:** Relatórios › Engajamento › Eventos; clique no evento para ver os parâmetros.
- **GA4, funil:** Explorar › Exploração de funil, com os passos `page_view` → `ver_secao` (`secao` = `planos`) → `signup_click`, e o detalhamento por "Versão da landing".
- **Teste local:** em `localhost` a `medir()` manda `debug_mode`, e os eventos aparecem em Administrador › DebugView.

Para usar `landing_versao`, `secao` e `pergunta` nos relatórios, cada um precisa de uma dimensão personalizada (Administrador › Definições personalizadas › Criar dimensão, escopo **Evento**): "Versão da landing", "Seção vista" e "Pergunta aberta". Sem elas, a API do GA4 recusa os relatórios do Tower que pedem esses campos.

## Números pequenos

Não tire conclusão com menos de **~100 visitas por versão**. Com 30 visitas, duas pessoas a mais clicando mudam a taxa em quase 7 pontos. Espere juntar, e compare semanas inteiras, porque a semana tem ritmo próprio (ensaio, evento, domingo).

## Privacidade

Sem SDK do Firebase, sem Google Signals, sem personalização de anúncios e nenhum dado pessoal em parâmetro: os parâmetros só levam chaves fixas da própria página. Como a tag ignora a configuração da página (o `allow_google_signals: false` do `<head>` não chega ao GA4), quem garante isso são as definições da propriedade: Administrador › Coleta e modificação de dados › Coleta de dados, com os indicadores do Google e a personalização de anúncios desligados. O pixel da Meta e a tag do Google Ads, quando ligados, estão descritos na Política de privacidade (`/privacidade/`, item 2 e 4).
