# Google Calendar para Noctalia

Widget de calendário do Google para o [Noctalia](https://noctalia.dev), com **layout 100% personalizável**: um documento JSON descreve cada elemento da interface, e o mesmo layout funciona no widget de desktop, no painel e no widget de barra.

O plugin usa a conta Google conectada em **Configurações → Calendário** do próprio Noctalia. Ele não faz OAuth, não guarda tokens e não acessa credenciais: apenas lê a visão unificada e somente-leitura exposta por `noctalia.calendarEvents()`.

## Recursos

- Grade de mês com navegação, dia selecionado, indicadores de eventos e números de semana opcionais
- Agenda do dia selecionado, da semana, do mês, de um período ou dos próximos eventos
- Presets prontos: **Mês + dia**, **Próximos 7 dias**, **Agenda futura** e **Mínimo**
- Layout personalizado por arquivo JSON ou JSON inline
- Sistema declarativo de nós: colunas, linhas, rolagem, rótulos, ícones, caixas, botões, imagens, separadores, espaçadores, grade mensal e agenda
- Placeholders como `{{today.date}}`, `{{next.title}}`, `{{event.timeRange}}` e `{{day.events}}`
- Cores acompanham o tema do Noctalia (paleta, `#RRGGBB` ou `#RRGGBBAA`) ou podem ser personalizadas por configuração (destaque, texto, fundo, bordas, cartões e eventos)
- Widget de barra com formato configurável, tooltip com os próximos eventos e clique para abrir o painel
- Painel flutuante com altura pelo conteúdo, navegação por teclado (`←`, `→`, `T`) e clique no evento para abrir o link
- Filtros por calendário com curingas (`Trabalho`, `*family*`), opção de ocultar eventos passados e de mostrar/ocultar eventos de dia inteiro
- Interface em português (pt-BR) e inglês

## Requisitos

- Noctalia **v5.4.0 ou mais recente** (`plugin_api = 42`, necessário para `height = "content"` em painéis e para `noctalia.calendarEvents()`)
- Uma conta Google conectada em **Configurações → Calendário → Contas → Adicionar conta → Google**
- Secret Service (GNOME Keyring, KWallet, KeePassXC…) desbloqueado no login, pois o Noctalia guarda o refresh token do Google nele

O Google Calendar é autorizado pelo broker OAuth do Noctalia (`api.noctalia.dev`) com o escopo `calendar.readonly`. Não é preciso criar projeto no Google Cloud nem informar client secret.

## Instalação

Clone o repositório no diretório de plugins locais do Noctalia:

```bash
git clone git@github.com:pietrohansel/noctalia-google-calendar.git \
  ~/.local/share/noctalia/plugins/gcal
```

Ative o plugin:

```bash
noctalia msg plugins enable pietro/gcal
```

Também é possível ativar em **Configurações → Plugins → Google Calendar**.

Se você já está com o projeto local em `~/Projetos/noctalia-google-calendar`, copie a pasta:

```bash
mkdir -p ~/.local/share/noctalia/plugins
cp -r ~/Projetos/noctalia-google-calendar ~/.local/share/noctalia/plugins/gcal
noctalia msg plugins enable pietro/gcal
```

## Conectar Calendários

O Noctalia gerencia a integração com os serviços de calendário (Google, CalDAV, ICS, etc.). Para conectar sua conta Google:

1. Abra **Configurações → Calendário** e ative o serviço, se ainda não estiver ativo.
2. Em **Contas**, escolha **Adicionar conta → Google**.
3. Dê um id local (por exemplo `pessoal_google` ou `trabalho_google`) e pressione **Salvar e conectar**.
4. Aprove a tela de consentimento do Google no navegador.
5. Aguarde a primeira sincronização. Enquanto ela não termina, o widget mostra **“Aguardando a sincronização do Google Calendar…”** em vez de fingir que não há eventos.

**Calendários de outros serviços (CalDAV, ICS, etc.)**: O Noctalia também suporta CalDAV, ICS e outros. As contas são configuradas em **Configurações → Calendário → Contas** com os mesmos botões **Adicionar conta** e **Salvar e conectar**. O plugin recebe todos os eventos mesclados automaticamente.

Para escolher quais calendários exibir, edite a conta e ajuste a lista **Calendários** na barra lateral. Os filtros `include_calendars` e `exclude_calendars` também permitem ocultar calendários específicos via `settings.calendars` ou curinga `*` (exemplo: `exclude_calendars = ["*família*"]`).

## Usar o widget de desktop

Adicione pela interface (**Configurações → Desktop → Ativar editor → Adicionar widget**) ou declare no `~/.config/noctalia/config.toml`:

```toml
[desktop_widgets]
enabled = true
widget_order = ["gcal_calendar"]

[desktop_widgets.widget.gcal_calendar]
type = "pietro/gcal:calendar_desktop"
output = "DP-1"          # nome do conector, descrição, modelo ou serial
cx = 960.0
cy = 540.0
box_width = 0.0          # 0 = largura do layout
box_height = 0.0         # 0 = altura do conteúdo

[desktop_widgets.widget.gcal_calendar.settings]
layout_preset = "month"  # month | week | agenda | minimal | custom
```

`widget_order` é autoritativo quando existe: inclua o id do widget na lista. Se você já tem outros widgets, acrescente `"gcal_calendar"` sem remover os existentes.

## Usar o painel

O painel é aberto pelo widget de barra, por um botão no layout ou pela linha de comando:

```bash
noctalia msg panel-toggle pietro/gcal:calendar_panel
```

Ele abre flutuante, perto do clique, com altura ajustada ao conteúdo. Dentro do painel:

- `←` / `→` mudam o mês
- `T` volta para hoje
- clicar em um dia atualiza a agenda
- clicar em um evento com link abre o evento no navegador

## Usar o widget de barra

```toml
[widget.gcal]
type = "pietro/gcal:agenda_bar"
bar_format = "{time} {title}"
bar_glyph = "calendar-event"
bar_show_glyph = true
bar_hide_when_empty = false
bar_max_length = 48
bar_tooltip_count = 3
```

Depois adicione `"gcal"` à lista `left`, `center` ou `right` da sua barra. Exemplo:

```toml
[bar.default]
center = ["clock", "gcal"]
```

Clique no widget para abrir o painel.

Placeholders do `bar_format`:

| Placeholder | Valor |
| --- | --- |
| `{time}` | horário de início do próximo evento |
| `{time_range}` | intervalo completo (`09:30 - 10:15`) |
| `{title}` | título do próximo evento |
| `{calendar}` | nome do calendário |
| `{in}` | quanto falta (`em 2 h`, `em 15 min`) |
| `{count}` | quantidade de próximos eventos |
| `{date}` | data atual no formato configurado |

## Layout personalizável

O layout é um documento JSON. A precedência é:

1. **`layout_json`** (JSON inline, mais explícito)
2. **`layout_file`** (arquivo `.json`; caminhos relativos partem da pasta do plugin, `~` expande para o home)
3. **`layout_preset`** (`month`, `week`, `agenda`, `minimal`)
4. **`custom`**: exige `layout_json` ou `layout_file`

Exemplo mínimo:

```json
{
  "version": 1,
  "width": 380,
  "padding": 16,
  "gap": 10,
  "radius": 18,
  "fill": "surface_container/0.55",
  "border": "outline_variant/0.2",
  "borderWidth": 1,
  "items": [
    { "type": "monthNav", "showToday": true, "showEventCount": true },
    { "type": "monthGrid", "showEventDots": true, "maxDots": 3 },
    { "type": "separator" },
    {
      "type": "agenda",
      "scope": "selected",
      "limit": 4,
      "groupByDay": false
    }
  ]
}
```

Exemplo com cabeçalho próprio, agenda e template de evento:

```json
{
  "width": 360,
  "padding": 16,
  "gap": 10,
  "items": [
    {
      "type": "row",
      "align": "center",
      "gap": 10,
      "items": [
        { "type": "glyph", "name": "brand-google", "size": 18, "color": "$accent" },
        {
          "type": "column",
          "flexGrow": 1,
          "gap": 1,
          "items": [
            { "type": "label", "text": "{{today.weekday}}", "fontSize": 15, "fontWeight": "bold" },
            { "type": "label", "text": "{{today.date}}", "fontSize": 10, "color": "$muted" }
          ]
        },
        {
          "type": "button",
          "text": "Hoje",
          "variant": "outline",
          "controlSize": "sm",
          "action": "today"
        }
      ]
    },
    { "type": "separator", "spacing": 4 },
    {
      "type": "agenda",
      "scope": "upcoming",
      "limit": 8,
      "groupByDay": true,
      "showDayHeaders": true,
      "item": [
        {
          "type": "row",
          "gap": 8,
          "align": "center",
          "items": [
            {
              "type": "box",
              "width": 4,
              "height": 28,
              "radius": 2,
              "fill": "{{event.color}}"
            },
            {
              "type": "column",
              "flexGrow": 1,
              "gap": 1,
              "items": [
                { "type": "label", "text": "{{event.title}}", "fontSize": 13, "fontWeight": "medium" },
                { "type": "label", "text": "{{event.timeRange}} · {{event.calendar}}", "fontSize": 10, "color": "$muted" }
              ]
            },
            {
              "type": "glyph",
              "name": "external-link",
              "size": 12,
              "color": "$muted",
              "visible": "{{event.url}}"
            }
          ]
        }
      ]
    }
  ]
}
```

A referência completa de campos, nós, placeholders e ações está em **[docs/LAYOUT.md](docs/LAYOUT.md)**. Um exemplo maior e pronto para usar está em **[docs/examples/dashboard.json](docs/examples/dashboard.json)**.

Se o JSON for inválido, o widget não some: ele mostra um cartão de erro com a mensagem do parser e um botão para abrir as configurações.

### Altura fixa na agenda

Por padrão, a agenda (`type: "agenda"`) cresce verticalmente conforme o número de itens. Para fixar a altura e ter uma agenda rolável:

```json
{
  "type": "agenda",
  "scope": "selected",
  "limit": 10,
  "height": 300,
  "scroll": true
}
```

- `height`: altura fixa em pixels
- `scroll: true`: envolve a lista em um `ui.scroll`, permitindo rolar quando há mais itens do que cabem

Também é possível fixar a altura das células do monthGrid:

```json
{
  "type": "monthGrid",
  "cellHeight": 40,
  "cellHeightFixed": true
}
```

- `cellHeight`: altura de cada célula
- `cellHeightFixed: true`: impede que a célula cresça com o número de eventos; o conteúdo é truncado ou ajustado visualmente

### Cores

As cores seguem a paleta do tema por padrão. Em **Configurações → Plugins → Google Calendar**, mude `color_mode` para `custom` e preencha apenas os campos que quiser trocar. Campos vazios continuam usando a cor do tema (ou a cor definida pelo próprio layout JSON).

As substituições valem para o widget de desktop e para o painel, e são aplicadas sobre o documento de layout sem alterar o arquivo/preset:

| Campo | Onde aparece |
| --- | --- |
| `accent_color` | Dia selecionado, marcador de hoje, pontos de evento, botões e navegação |
| `text_color` | Títulos, números dos dias e texto principal |
| `muted_color` | Texto de apoio, dias de outro mês e metadados |
| `border_color` | Separadores, contornos e borda do widget |
| `card_color` | Cartões de evento e superfícies internas |
| `event_color` | Eventos sem cor própria de calendário |
| `background_color` | Fundo da superfície raiz do layout |

Um layout JSON também pode declarar suas próprias cores no bloco `colors` (veja `docs/LAYOUT.md`); as configurações personalizadas têm prioridade sobre elas quando o campo correspondente não estiver vazio.

## Configurações

### Plugin (compartilhadas por todas as entradas)

| Chave | Padrão | Descrição |
| --- | --- | --- |
| `refresh_seconds` | `60` | Intervalo de atualização, em segundos (15–3600) |
| `week_start` | `monday` | Primeiro dia da semana: `monday`, `sunday` ou `saturday` |
| `time_format` | `system` | `system`, `24h` ou `12h` |
| `date_format` | vazio | Padrão strftime para datas; vazio usa o formato do shell |
| `max_events` | `8` | Limite padrão das agendas (1–50) |
| `days_ahead` | `30` | Até quantos dias à frente buscar próximos eventos (1–365) |
| `include_calendars` | vazio | Lista de calendários a incluir; aceita `*`; vazio inclui todos |
| `exclude_calendars` | vazio | Lista de calendários a excluir; aceita `*` |
| `hide_past` | `true` | Ocultar eventos que já terminaram |
| `show_all_day` | `true` | Mostrar eventos de dia inteiro |
| `color_mode` | `theme` | `theme` usa a paleta do tema; `custom` libera as cores abaixo |
| `accent_color` | vazio | Destaque: dia selecionado, hoje, pontos de evento e navegação |
| `text_color` | vazio | Texto principal (dias e títulos) |
| `muted_color` | vazio | Texto secundário, dias de outro mês e metadados |
| `border_color` | vazio | Separadores, contornos e borda do widget |
| `card_color` | vazio | Cartões de evento e superfícies internas |
| `event_color` | vazio | Reserva para eventos sem cor de calendário |
| `background_color` | vazio | Fundo da superfície raiz do layout |

### Widget de desktop e painel

| Chave | Padrão | Descrição |
| --- | --- | --- |
| `layout_preset` | `month` | `month`, `week`, `agenda`, `minimal` ou `custom` |
| `layout_file` | vazio | Caminho para um documento JSON de layout |
| `layout_json` | vazio | Documento JSON inline; vence o arquivo e o preset |

### Widget de barra

| Chave | Padrão | Descrição |
| --- | --- | --- |
| `bar_format` | `{time} {title}` | Texto da barra com os placeholders acima |
| `bar_glyph` | `calendar-event` | Ícone Tabler/Nerd-Font |
| `bar_show_glyph` | `true` | Mostrar o ícone |
| `bar_hide_when_empty` | `false` | Ocultar o widget quando não houver próximos eventos |
| `bar_max_length` | `48` | Truncar o texto nesse número de caracteres |
| `bar_tooltip_count` | `3` | Quantos eventos listar no tooltip |

## Como funciona

```text
plugin.toml                 manifesto, entradas e schema de configurações
desktop_widget.luau         entrada do widget de desktop
panel.luau                  entrada do painel
bar_widget.luau             entrada do widget de barra
lib/app.luau                controlador compartilhado: mês visível, dia selecionado,
                            carregamento de layout, ações e ciclo de render
lib/calendar.luau           normalização, filtros, seleção, grade mensal, formatação e links
lib/layout.luau             motor declarativo: JSON -> ui.*, placeholders e ações
presets/*.json              presets month, week, agenda e minimal
translations/*.json         textos em inglês e pt-BR
docs/LAYOUT.md              referência do formato de layout
docs/examples/              exemplos prontos
tests/run.lua               testes com stubs de noctalia/ui
```

O plugin não fala com a API do Google. Ele lê `noctalia.calendarEvents()`, que já contém eventos recorrentes expandidos, cores, nomes de calendário, local e link. O Noctalia mantém o cache criptografado e o modo offline; o plugin apenas apresenta os dados.

## Segurança e privacidade

- O plugin **não** recebe, guarda ou lê tokens, senhas ou credenciais Google.
- A autorização acontece no Noctalia, com escopo `calendar.readonly`.
- A visão do calendário é somente-leitura: o plugin não cria, edita nem apaga eventos.
- Links de eventos já chegam filtrados por esquema pelo Noctalia; o plugin só aceita `http`, `https` e `mailto`.
- Com `[shell].offline_mode = true`, o Noctalia não faz tráfego de rede e o cache local continua disponível quando há chave de armazenamento.

## Solução de problemas

**O widget mostra “Aguardando a sincronização do Google Calendar…”**

`noctalia.calendarEvents()` retorna `nil` até a primeira sincronização bem-sucedida. Abra **Configurações → Calendário → Contas**, verifique o status da conta e use **Retry** ou **Reconnect** se necessário.

**Não aparece nenhum evento**

- Confira se o calendário está marcado na conta Google (barra lateral ou lista **Calendários**).
- Verifique `include_calendars` / `exclude_calendars`; um padrão de inclusão que não casa com nenhum nome esconde tudo.
- `hide_past = true` esconde eventos já encerrados; `show_all_day = false` esconde os de dia inteiro.
- O Google pode ter eventos em calendários compartilhados que não estão sincronizados.

**O widget de barra está vazio**

- `bar_format` pode estar vazio ou conter apenas placeholders desconhecidos.
- `bar_hide_when_empty = true` oculta o widget quando não há próximos eventos.
- O texto é truncado em `bar_max_length`.

**Aparece um cartão “Erro no layout”**

Valide o JSON:

```bash
python3 -m json.tool layout.json > /dev/null
```

Confira também se `items` é um array e se cada nó tem um `type` conhecido. O cartão tem um botão **Abrir ajustes**.

**As horas estão erradas**

Ajuste `time_format` e `date_format`. Os horários vêm de `startMs`/`endMs` no fuso local do sistema; não há conversão de fuso dentro do plugin.

**A conta Google desconectou**

Edite a conta em **Configurações → Calendário → Contas** e pressione **Salvar e conectar** novamente. Se o Secret Service estiver indisponível ou bloqueado, desbloqueie o keyring e use **Retry**.

## Desenvolvimento

Valide o manifesto, os presets e as traduções:

```bash
python3 - <<'PY'
import json, tomllib, glob
with open("plugin.toml", "rb") as f:
    tomllib.load(f)
for path in glob.glob("presets/*.json") + glob.glob("translations/*.json"):
    json.load(open(path))
print("ok")
PY
```

Cheque a sintaxe Luau com o Lua 5.4 (os scripts usam a sintaxe compatível com Luau que o `luac5.4` aceita):

```bash
for f in *.luau lib/*.luau; do luac5.4 -p "$f"; done
```

Rode os testes com stubs de `noctalia` e `ui`:

```bash
lua5.4 tests/run.lua
```

Os testes carregam os scripts reais, percorrem os presets, exercitam navegação, seleção, filtros, layout inválido, layout customizado, widget de barra, desktop e painel.

## Licença

MIT. Veja [LICENSE](LICENSE).
