# Formato de layout

O layout é um documento JSON que o plugin traduz para a árvore declarativa `ui.*` do Noctalia. O mesmo documento é usado pelo widget de desktop, pelo painel e pelos exemplos; nada nele é específico de uma superfície.

## Ordem de precedência

1. `layout_json` — JSON inline nas configurações da entrada
2. `layout_file` — caminho para um arquivo `.json` (relativo à pasta do plugin; `~` expande para o home)
3. `layout_preset` — `month`, `week`, `agenda` ou `minimal`
4. `custom` — exige `layout_json` ou `layout_file`

Se o JSON for inválido, o plugin mostra um cartão de erro com a mensagem e um botão para abrir as configurações.

## Documento

```json
{
  "version": 1,
  "width": 380,
  "padding": 16,
  "gap": 12,
  "radius": 18,
  "fill": "surface_container/0.55",
  "border": "outline_variant/0.2",
  "borderWidth": 1,
  "colors": {
    "text": "on_surface",
    "muted": "on_surface_variant",
    "accent": "primary",
    "event": "primary",
    "border": "outline_variant/0.25",
    "card": "surface_container/0.55"
  },
  "items": [
    { "type": "monthNav" },
    { "type": "monthGrid" }
  ]
}
```

| Campo | Tipo | Padrão | Descrição |
| --- | --- | --- | --- |
| `version` | número | `1` | Reservado para evolução do formato; atualmente informativo |
| `width` | número | `380` | Largura do widget de desktop. O painel ignora e usa a largura da entrada `[[panel]]` |
| `padding` | número | `16` | Padding interno da raiz |
| `gap` | número | `12` | Espaço entre os itens da raiz |
| `radius` | número | `18` | Raio da raiz |
| `fill` | cor | transparente | Fundo da raiz |
| `border` | cor | nenhum | Borda da raiz |
| `borderWidth` | número | nenhum | Espessura da borda da raiz |
| `colors` | objeto | ver acima | Paleta nomeada usada por `$text`, `$muted`, `$accent`, `$event`, `$border` e `$card` |
| `items` | array | obrigatório | Nós filhos da raiz |

### Cores

Uma cor pode ser:

- um papel da paleta: `primary`, `on_surface`, `surface_container`, `outline_variant`…
- um papel com alfa: `primary/0.6`, `surface_container/0.55`
- um hexadecimal: `#4285f4`, `#4285f480`
- um nome da paleta do documento com `$`: `$accent`, `$muted`, `$border`, `$card`, `$event`, `$text`
- um nome com alfa: `$accent/0.28`
- um placeholder que resolva para uma cor: `{{event.color}}`

O tema é aplicado ao vivo: papéis da paleta acompanham a troca de tema; hexadecimais ficam fixos.

As configurações do plugin têm um grupo de cores (`color_mode = "custom"`). Quando um campo como `accent_color` ou `background_color` está preenchido, ele substitui o slot equivalente do documento (`$accent`, `fill`, `$border`, `$card`, `$event`, `$text`, `$muted`) sem alterar o arquivo ou preset. Campos vazios preservam o que o layout declarou.

## Propriedades comuns

Todo nó aceita:

| Propriedade | Tipo | Descrição |
| --- | --- | --- |
| `type` | string | Tipo do nó |
| `key` | string | Chave estável para re-renderização e `revealKey` |
| `visible` | bool ou template | Se falso, o nó não é renderizado. Um template vazio, `"false"`, `"0"` ou `"nil"` conta como falso |
| `width` / `height` | número | Tamanho fixo em pixels lógicos |
| `minWidth` / `minHeight` | número | Tamanho mínimo |
| `flexGrow` | número | Fator de crescimento no eixo principal |
| `opacity` | número | Opacidade (0–1) |
| `tooltip` | string | Tooltip interpolado; suportado em `row`, `column`, `box`, `button` e `image` |

Contêineres e caixas também aceitam `action` e `actionArg` para clique (veja [Ações](#ações)).

## Contêineres

### `row` e `column`

```json
{
  "type": "row",
  "gap": 8,
  "padding": 6,
  "paddingH": 8,
  "paddingV": 4,
  "align": "center",
  "justify": "space_between",
  "fill": "$card",
  "radius": 10,
  "border": "$border",
  "borderWidth": 1,
  "items": []
}
```

| Propriedade | Padrão | Descrição |
| --- | --- | --- |
| `gap` | `0` | Espaço entre filhos |
| `padding` | `0` | Padding em todos os lados |
| `paddingH` / `paddingV` | `0` | Padding horizontal / vertical |
| `align` | `stretch` | Alinhamento no eixo cruzado: `start`, `center`, `end`, `stretch` |
| `justify` | `start` | Distribuição no eixo principal: `start`, `center`, `end`, `space_between` |
| `fill` | nenhum | Fundo |
| `radius` | `0` | Raio |
| `border` | nenhum | Borda |
| `borderWidth` | `0` | Espessura da borda |

### `scroll`

Aceita as mesmas propriedades de `column`, mais:

| Propriedade | Padrão | Descrição |
| --- | --- | --- |
| `height` | conteúdo | Altura da área rolável; use um número para limitar |

Use `scroll` quando a agenda puder crescer além do painel. O nó `agenda` também tem um atalho `"scroll": true` (veja abaixo).

## Nós de conteúdo

### `label`

```json
{
  "type": "label",
  "text": "{{event.title}}",
  "fontSize": 13,
  "fontWeight": "medium",
  "color": "$text",
  "maxLines": 1,
  "textAlign": "start"
}
```

| Propriedade | Padrão | Descrição |
| --- | --- | --- |
| `text` | `""` | Texto com placeholders `{{...}}` |
| `fontSize` | herdado | Tamanho da fonte |
| `fontWeight` | herdado | `thin`, `light`, `regular`, `medium`, `semibold`, `bold`, `heavy` |
| `fontFamily` | herdado | Família carregada com `noctalia.loadFont` |
| `baseline` | `text` | `text`, `textFixedHeight`, `inkCentered`, `pictographic` |
| `color` | `$text` | Cor do texto |
| `maxWidth` | ilimitado | Largura máxima |
| `maxLines` | ilimitado | Número máximo de linhas |
| `textAlign` | `start` | `start`, `center`, `end` |

### `glyph`

```json
{ "type": "glyph", "name": "calendar-event", "size": 16, "color": "$accent" }
```

| Propriedade | Padrão | Descrição |
| --- | --- | --- |
| `name` | `circle` | Nome de ícone Tabler/Nerd-Font |
| `size` | `14` | Tamanho em pixels |
| `color` | `$text` | Cor |

### `separator`

```json
{ "type": "separator", "orientation": "horizontal", "thickness": 1, "spacing": 8, "color": "$border" }
```

`divider` é um alias de `separator`.

### `spacer`

```json
{ "type": "spacer", "flexGrow": 1 }
```

### `box`

```json
{
  "type": "box",
  "fill": "$card",
  "radius": 10,
  "border": "$border",
  "borderWidth": 1,
  "softness": 0,
  "width": 4,
  "height": 28,
  "tooltip": "{{event.calendar}}",
  "items": []
}
```

`box` não tem padding próprio; use um `column`/`row` dentro dele quando precisar de espaço interno.

### `button`

```json
{
  "type": "button",
  "text": "Hoje",
  "variant": "outline",
  "controlSize": "sm",
  "tooltip": "{{tr.today}}",
  "action": "today"
}
```

| Propriedade | Padrão | Descrição |
| --- | --- | --- |
| `text` / `label` | vazio | Texto; `label` é alias |
| `glyph` | nenhum | Ícone; se só houver ícone, o texto é limpo |
| `variant` | `default` | `default`, `primary`, `secondary`, `destructive`, `outline`, `ghost` |
| `contentAlign` | `center` | `start`, `center`, `end` |
| `controlSize` | `md` | `sm`, `md`, `lg` |
| `fontSize` / `glyphSize` | herdado | Tamanhos |
| `enabled` | `true` | Habilita/desabilita |
| `selected` | `false` | Estado selecionado |
| `action` / `actionArg` | nenhum | Clique |

### `image`

```json
{
  "type": "image",
  "path": "assets/logo.png",
  "fit": "contain",
  "width": 32,
  "height": 32,
  "radius": 6
}
```

`path` é relativo à pasta do plugin, `~/...` ou absoluto. Formatos suportados pelo host: PNG, JPEG, WebP, SVG e GIF.

### `eventDots`

```json
{ "type": "eventDots", "count": "{{day.events}}", "max": 3, "size": 4, "gap": 3, "color": "$accent" }
```

| Propriedade | Padrão | Descrição |
| --- | --- | --- |
| `count` | `0` | Número ou template |
| `max` | `3` | Máximo de pontos |
| `size` | `4` | Diâmetro |
| `gap` | `3` | Espaço entre pontos |
| `color` | `$accent` | Cor |

## Nós dinâmicos

### `monthNav`

```json
{
  "type": "monthNav",
  "titleFormat": "%B %Y",
  "showEventCount": true,
  "showToday": true,
  "showPrev": true,
  "showNext": true
}
```

| Propriedade | Padrão | Descrição |
| --- | --- | --- |
| `title` | — | Título com placeholders; se ausente usa `titleFormat` sobre o início do mês |
| `titleFormat` | `%B %Y` | Formato do título |
| `subtitle` | — | Subtítulo com placeholders |
| `subtitleFormat` | — | Formato do subtítulo (strftime) |
| `showEventCount` | `false` | Usa a contagem de eventos do mês como subtítulo |
| `titleFontSize` | `17` | Tamanho do título |
| `titleWeight` | `bold` | Peso do título |
| `titleColor` | `$text` | Cor do título |
| `titleGap` | `1` | Espaço entre título e subtítulo |
| `subtitleFontSize` | `11` | Tamanho do subtítulo |
| `subtitleColor` | `$muted` | Cor do subtítulo |
| `showPrev` / `showNext` | `true` | Botões de navegação |
| `prevGlyph` / `nextGlyph` | `chevron-left` / `chevron-right` | Ícones |
| `buttonVariant` | `ghost` | Variante dos botões de navegação |
| `showToday` | `true` | Botão “Hoje” |
| `todayText` | tradução | Texto do botão |
| `todayGlyph` | — | Se definido, usa só o ícone |
| `todayVariant` | `outline` | Variante do botão |
| `gap` | `4` | Espaço entre os grupos |

Clique na seta muda o mês; o botão “Hoje” volta ao mês atual.

### `monthGrid`

```json
{
  "type": "monthGrid",
  "weekStart": "monday",
  "showWeekdays": true,
  "showWeekNumbers": false,
  "showEventDots": true,
  "maxDots": 3,
  "cellHeight": 38
}
```

| Propriedade | Padrão | Descrição |
| --- | --- | --- |
| `weekStart` | configuração global | `monday`, `sunday`, `saturday` |
| `showWeekdays` | `true` | Linha de cabeçalho com os dias |
| `weekdayLabels` | — | Array de 7 strings para os cabeçalhos |
| `weekdayFormat` | `%a` | Formato dos cabeçalhos quando `weekdayLabels` não é usado |
| `weekdayFontSize` | `10` | Tamanho dos cabeçalhos |
| `weekdayWeight` | `medium` | Peso dos cabeçalhos |
| `weekdayColor` | `$muted` | Cor dos cabeçalhos |
| `showWeekNumbers` | `false` | Coluna de números ISO |
| `weekNumberWidth` | `22` | Largura da coluna |
| `weekNumberFontSize` | `9` | Tamanho |
| `weekNumberColor` | `$muted` | Cor |
| `cellHeight` | `38` | Altura de cada célula |
| `cellHeightFixed` | `false` | Quando `true`, fixa a altura de cada célula independentemente do número de eventos |
| `cellFillColor` | — | Cor de fundo customizada para todas as células |
| `cellBorderColor` | — | Cor da borda de cada célula |
| `cellBorderWidth` | `1` | Espessura da borda |
| `cellGap` | `2` | Espaço horizontal entre células |
| `rowGap` | `2` | Espaço vertical entre semanas |
| `cellGapInside` | `2` | Espaço interno da célula |
| `cellPaddingV` | `3` | Padding vertical da célula |
| `cellRadius` | `8` | Raio da célula |
| `showOtherDays` | `true` | Mostra dias do mês anterior/seguinte |
| `otherMonthOpacity` | `0.55` | Opacidade dos dias fora do mês |
| `otherMonthColor` | `$muted/0.5` | Cor dos dias fora do mês |
| `dayFontSize` | `13` | Tamanho do número |
| `dayWeight` | `regular` | Peso do número |
| `dayColor` | `$text` | Cor do número |
| `weekendColor` | — | Cor opcional para sábado/domingo |
| `selectedFill` | `$accent/0.28` | Fundo do dia selecionado |
| `todayFill` | `$accent/0.16` | Fundo de hoje |
| `todayColor` | `$accent` | Cor de hoje/selecionado |
| `showEventDots` | `true` | Pontos de eventos |
| `maxDots` | `3` | Máximo de pontos |
| `eventDotSize` | `4` | Diâmetro |
| `eventDotColor` | `$accent` | Cor |
| `eventDotGap` | `2` | Espaço |
| `cellItems` | — | Array de nós que substitui o número + pontos dentro da célula |
| `cellTooltip` | — | Tooltip da célula, com o contexto `day` |

Dentro de `cellItems` e `cellTooltip`, use `{{day.*}}`:

| Placeholder | Valor |
| --- | --- |
| `{{day.key}}` | `2026-12-02` |
| `{{day.number}}` / `{{day.day}}` | dia do mês |
| `{{day.month}}` / `{{day.year}}` | mês / ano |
| `{{day.date}}` | data formatada |
| `{{day.weekday}}` | nome do dia |
| `{{day.wday}}` | dia da semana (1 = domingo) |
| `{{day.inMonth}}` | `true`/`false` |
| `{{day.isToday}}` / `{{day.isSelected}}` | `true`/`false` |
| `{{day.events}}` | quantidade de eventos naquele dia |
| `{{day.hasEvents}}` | `true`/`false` |

Exemplo de célula com número e pontos:

```json
{
  "type": "monthGrid",
  "cellItems": [
    { "type": "label", "text": "{{day.number}}", "fontSize": 13, "textAlign": "center" },
    { "type": "eventDots", "count": "{{day.events}}", "max": 3 }
  ]
}
```

Clicar em uma célula seleciona o dia; clicar em um dia de outro mês também navega para aquele mês. Com `showOtherDays: false`, os dias de fora continuam visíveis (esmaecidos), mas não respondem ao clique.

### `agenda`

```json
{
  "type": "agenda",
  "scope": "upcoming",
  "limit": 8,
  "groupByDay": true,
  "showDayHeaders": true,
  "separatorBetweenDays": true,
  "showLocation": false,
  "height": 300
}
```

| Propriedade | Padrão | Descrição |
| --- | --- | --- |
| `scope` | `upcoming` | `today`, `selected`, `week`, `month`, `allDay`, `all`, `next`, `upcoming` |
| `limit` | `max_events` | Máximo de eventos |
| `height` | `240` (com scroll) | Altura fixa; sem valor, a agenda cresce conforme os itens |
| `scroll` | `false` | Envolve a lista em `ui.scroll` (recomendado quando `height` é definido) |
| `daysAhead` | `days_ahead` | Janela de busca para `upcoming`, `allDay` etc. |
| `hidePast` | `hide_past` | Oculta eventos encerrados; `false` inclui passados |
| `showAllDay` | `show_all_day` | Inclui eventos de dia inteiro |
| `groupByDay` | `false` | Agrupa por dia |
| `showDayHeaders` | `true` | Cabeçalho de dia quando `groupByDay` |
| `separatorBetweenDays` | `false` | Separador entre grupos de dias |
| `separatorSpacing` | `5` | Espaço do separador |
| `separatorColor` | `$border` | Cor do separador |
| `dayHeaderFormat` | `date_format` | Formato do cabeçalho de dia |
| `dayHeaderFontSize` | `11` | Tamanho do cabeçalho |
| `dayHeaderWeight` | `bold` | Peso do cabeçalho |
| `dayHeaderColor` | `$text` | Cor do cabeçalho |
| `showColorBar` | `true` | Barra colorida ao lado do evento |
| `colorBarWidth` | `4` | Largura da barra |
| `colorBarHeight` | `30` | Altura da barra |
| `colorBarRadius` | `2` | Raio da barra |
| `titleFontSize` | `13` | Tamanho do título |
| `titleWeight` | `medium` | Peso do título |
| `titleColor` | — | Cor do título (padrão do tema) |
| `titleMaxLines` | `1` | Máximo de linhas do título |
| `showTime` | `true` | Mostra horário/intervalo |
| `showCalendar` | `true` | Mostra nome do calendário |
| `showLocation` | `false` | Mostra local |
| `showUrlGlyph` | `true` | Mostra ícone de link quando houver URL |
| `metaFontSize` | `10` | Tamanho dos metadados |
| `metaColor` | `$muted` | Cor dos metadados |
| `metaGap` | `6` | Espaço entre metadados |
| `locationFontSize` | `10` | Tamanho do local |
| `locationColor` | `$muted` | Cor do local |
| `lineGap` | `1` | Espaço entre linhas do evento |
| `itemGap` | `8` | Espaço entre barra e conteúdo |
| `itemPaddingV` | `3` | Padding vertical do item |
| `itemPaddingH` | `4` | Padding horizontal |
| `itemRadius` | `6` | Raio do item |
| `itemFill` | — | Fundo do item |
| `urlGlyphSize` | `12` | Tamanho do ícone de link |
| `item` | — | Array de nós usado como template de cada evento |
| `pendingText` | tradução | Texto enquanto não há sincronização |
| `emptyText` | tradução | Texto quando não há eventos |
| `emptyFontSize` | `11` | Tamanho do texto vazio |
| `emptyColor` | `$muted` | Cor do texto vazio |

#### Escopos#### Escopos

| Escopo | Intervalo |
| --- | --- |
| `today` | Dia de hoje (eventos que o cruzam) |
| `selected` | Dia selecionado na grade |
| `week` | Próximos 7 dias a partir de hoje |
| `month` | Mês exibido na grade |
| `allDay` | Eventos de dia inteiro a partir de agora |
| `all` | Todos os eventos, respeitando `hidePast` |
| `next` | O próximo evento que ainda não terminou |
| `upcoming` | De agora até `daysAhead` |

#### Template de evento (`item`)

Quando `item` é um array, ele substitui o item padrão. O contexto ganha `event`:

| Placeholder | Valor |
| --- | --- |
| `{{event.id}}` | id do evento |
| `{{event.title}}` | título |
| `{{event.time}}` | horário de início |
| `{{event.endTime}}` | horário de fim |
| `{{event.timeRange}}` | intervalo completo |
| `{{event.date}}` | data formatada |
| `{{event.location}}` | local |
| `{{event.calendar}}` | nome do calendário |
| `{{event.color}}` | cor do calendário (ou `primary`) |
| `{{event.url}}` | link (vazio quando não há) |
| `{{event.allDay}}` | `true`/`false` |
| `{{event.isNow}}` | `true` se está acontecendo |
| `{{event.isSoon}}` | `true` se começa em até 15 min |
| `{{event.duration}}` | duração formatada |
| `{{event.startMs}}` / `{{event.endMs}}` | timestamps em ms |
| `{{event.index}}` | posição na lista (1-based) |

Um `button`, `row` ou `box` dentro do template pode ter `"action": "openEvent"` para abrir o link do evento.

## Contexto global

Disponível em qualquer nó:

| Placeholder | Valor |
| --- | --- |
| `{{today.key}}` | data de hoje `YYYY-MM-DD` |
| `{{today.year}}`, `{{today.month}}`, `{{today.day}}` | partes da data |
| `{{today.date}}` | data formatada |
| `{{today.time}}` | hora formatada |
| `{{today.weekday}}` | nome do dia |
| `{{selected.key}}`, `{{selected.date}}`, `{{selected.weekday}}` | dia selecionado |
| `{{view.year}}`, `{{view.month}}` | mês exibido |
| `{{view.startMs}}` | início do mês em ms |
| `{{view.title}}` | `Dezembro 2026` |
| `{{view.month_name}}` | `Dezembro` |
| `{{view.event_count}}` | eventos no mês |
| `{{sync.ready}}` | `true` depois da primeira sincronização |
| `{{sync.text}}` | texto de sincronização |
| `{{sync.count}}` | total de eventos carregados |
| `{{next.title}}`, `{{next.time}}`, `{{next.timeRange}}`, `{{next.date}}` | próximo evento |
| `{{next.location}}`, `{{next.calendar}}`, `{{next.color}}`, `{{next.url}}` | próximo evento |
| `{{next.in}}` | quanto falta (`em 2 h`) |
| `{{next.allDay}}`, `{{next.isNow}}`, `{{next.isSoon}}` | estados |
| `{{host}}` | `desktop` ou `panel` |
| `{{tr.today}}`, `{{tr.no_events}}`, `{{tr.syncing}}` | traduções |
| `{{tr.open_event}}`, `{{tr.open_settings}}` | traduções |
| `{{tr.event_count}}` | contagem pluralizada |

`{{next}}` existe sempre; quando não há próximo evento, os campos ficam vazios e `title` recebe “Nenhum evento”.

## Ações

Use `action` em `button`, `row`, `column`, `scroll`, `box` ou `image`:

| Ação | Argumento | Efeito |
| --- | --- | --- |
| `prevMonth` | — | Mês anterior |
| `nextMonth` | — | Próximo mês |
| `today` | — | Volta para hoje |
| `selectDay` | `YYYY-MM-DD` | Seleciona um dia |
| `refresh` | — | Re-renderiza |
| `openSettings` | — | Abre as configurações do plugin |
| `openPanel` | — | Abre o painel |
| `closePanel` | — | Fecha o painel |
| `openEvent` | URL ou vazio | Abre o link; vazio usa `{{event.url}}` do contexto |

`actionArg` é interpolado antes de ser entregue à ação. Exemplo:

```json
{ "type": "button", "glyph": "calendar", "action": "selectDay", "actionArg": "{{today.key}}" }
```

## Exemplo completo

O arquivo [examples/dashboard.json](examples/dashboard.json) combina cabeçalho, grade mensal, agenda agrupada e um template de evento com barra de cor. Use-o como `layout_file` ou copie o conteúdo para `layout_json`.

## Dicas

- Para uma agenda rolável dentro do painel, use `"scroll": true` e um `height`; sem altura limitada o `ui.scroll` não rola.
- Para esconder um bloco quando não há próximo evento, use `"visible": "{{next.url}}"` ou `"visible": "{{sync.ready}}"`.
- Para alinhar a grade e a agenda lado a lado no desktop, coloque `monthGrid` e `agenda` dentro de um `row` com `flexGrow` apropriado.
- Para mudar só as cores, use o objeto `colors` e referencie com `$nome`; assim o layout continua legível.
- Valide o JSON com `python3 -m json.tool` antes de colar no campo inline.
