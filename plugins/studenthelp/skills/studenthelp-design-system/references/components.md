# Компоненттер

Кілттер (key) кітапхана жарияланғаннан кейін пайда болады. Жариялағаннан кейін Claude-тан сұра:
«Файлды оқып, әр компоненттің key мәнін осы кестеге қос».

| Компонент | Variants | States | Properties | Key |
|---|---|---|---|---|
| Button | Type: Primary, Secondary, Ghost, Destructive · Size: M, S | Default, Hover, Pressed, Focus, Disabled, Loading | Label (Text), Show icon (Boolean), Icon (Instance swap) | — |
| Input | — | Default, Hover, Focus, Filled, Error, Success, Disabled | Label, Value, Helper (Text), Required, Show helper (Boolean), Icon (Instance swap) | — |
| Tab | — | Selected: False, True | Label | — |
| Segmented | — | — | 2 × Tab | — |
| Chip | — | Selected: False, True | Label, Icon | — |
| Switch | — | Off, On, Disabled | — | — |
| Avatar | Size: S 28, M 40, L 64 | — | Initial | — |
| Day | — | Default, Today, Selected | Day, Date | — |
| Badge | Type: Free, Pro, Level, Neutral, Error | — | Show icon | — |
| Alert | Type: Success, Warning, Error, Info | — | Show title, Text | — |
| Toast | Type: Success, Error | — | Text | — |
| Progress / XP | — | — | Level, Value | — |
| Stat card | Tone: Indigo, Blue, Green, Yellow | — | Value, Label, Icon | — |
| Empty state | — | — | Title, Text, Show action, Icon | — |
| Achievement | — | Earned: False, True | Title | — |
| Course card | Access: Free, Pro | — | Title, Description, Meta, Icon | — |
| Nav item | — | Selected: False, True | Label, Icon | — |
| Bottom nav item | — | Selected: False, True | Label, Icon | — |
| App header / Desktop | — | — | 4 × Nav item, bell, avatar | — |
| App header / Mobile | — | — | Title | — |
| Bottom navigation | — | — | 4 × Bottom nav item | — |
| Greeting block | — | — | Date, Title, Show button | — |

## Батон түстері (Type × State)

| Type | Default | Hover | Pressed | Disabled |
|---|---|---|---|---|
| Primary | color/primary + color/on-primary | color/primary-hover | color/primary-pressed | color/surface-2 + color/text-muted |
| Secondary | color/primary-soft + color/on-soft, жиегі color/secondary-border | color/primary-soft-hover | color/primary-soft-pressed | color/surface-2 |
| Ghost | фонсыз + color/on-soft | color/primary-soft | color/primary-soft-hover | color/text-muted |
| Destructive | color/error-soft + color/error, жиегі color/error-border | color/error-soft-hover | color/error-soft-pressed | color/surface-2 |

Focus: 3 px сақина color/focus, батоннан 2 px сыртта.
