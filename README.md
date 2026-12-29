# 🐰 SlyBunny Design System

> Seus hábitos, do seu jeitinho. Com uma coelha esperta de olho em você.

Design system do **SlyBunny**, um app de hábitos gamificado, mobile-first e com temas Dark e Light. Projeto entregue no desafio **Criando o seu Primeiro Design System**.

## 🔗 Links úteis

- **[Abrir o design system no Figma](https://www.figma.com/design/ojir1YFuLHGlRpyfp4G6er/SlyBunny-%E2%80%94-Design-System?node-id=0-1)**

## 🎯 Sobre o desafio

O desafio pede a construção de um design system com seus componentes e guia de cores. Este projeto reúne, em um só arquivo do Figma, as fundações, os componentes documentados e as telas montadas com eles.

## 🧭 Princípios

- **Tokens, nunca hex:** componentes e telas usam só variáveis. Trocar o tema é trocar o modo.
- **A escala manda:** o design se adapta à escala, não o contrário.
- **Cor tem significado fixo:** rosa é ação principal, laranja é ofensiva, azul é diamante, verde é sucesso.
- **Nunca só por cor:** concluído tem ícone, erro tem texto.
- **Tocável parece tocável:** sombra sólida só no que se toca, com área mínima de 44px.
- **A coelha em momentos:** hero, tela vazia, comemoração e lembrete.

## 🎨 Fundações

### Cores

83 cores primitivas em 8 rampas. As telas usam os tokens semânticos, que têm um valor para cada tema.

| Token | Dark | Light | Uso |
|---|---|---|---|
| `bg/canvas` | `#131F24` | `#F1F6F8` | Fundo das telas |
| `bg/surface` | `#1C292E` | `#FFFFFF` | Cards |
| `text/primary` | `#F1F6F8` | `#131F24` | Títulos e corpo |
| `text/secondary` | `#A4B4BB` | `#47555B` | Subtítulos |
| `brand/primary` | `#FF6FA0` | `#FF6FA0` | Ação principal |
| `feedback/success` | `#31C481` | `#0D764A` | Missão concluída |
| `feedback/danger` | `#FD7A73` | `#AC3030` | Erro |
| `feedback/warning` | `#CEA10C` | `#7B5F00` | Avisos |
| `game/streak` | `#EF8B30` | `#934F04` | Ofensiva |
| `game/gem` | `#40B3F4` | `#086B99` | Diamantes |

### Tipografia

Fonte **Nunito**, em 11 estilos.

| Estilo | Tamanho / linha | Peso |
|---|---|---|
| `display` | 28 / 34 | 900 |
| `title-lg` | 22 / 28 | 800 |
| `title-md` | 18 / 24 | 800 |
| `title-sm` | 16 / 22 | 700 |
| `body` | 15 / 22 | 600 |
| `body-sm` | 13 / 18 | 600 |
| `label` | 14 / 18 | 800 |
| `label-sm` | 13 / 18 | 800 |
| `overline` | 11 / 14 | 800 |
| `caption` | 12 / 16 | 700 |
| `numeric` | 20 / 24 | 900 |

### Espaço, forma e movimento

- **Espaçamento:** 0, 2, 4, 8, 12, 16, 20, 24, 32 e 48px
- **Raios:** 8, 12, 16, 24 e 999px
- **Bordas:** 2px (padrão) e 3px (seleção)
- **Grade:** 390px, 4 colunas, margem de 16px
- **Movimento:** 120, 200, 400 e 800ms, com alternativa para `prefers-reduced-motion`

O arquivo também documenta elevação, ícones, ilustração e voz e tom.

## 🧩 Componentes

33 páginas de componentes, cada uma com sua documentação:

- **Ações:** Button, IconButton, Chip
- **Formulário:** Input, Checkbox, Switch, Stepper
- **Navegação:** TopBar, BottomNav, SectionHeader, SettingsRow
- **Cards:** Card, HeroCard, MissionCard, GoalCard, StatCard, NoteCard, PassportCard
- **Conteúdo:** Accordion, Carousel, Avatar, Badge, Tag, SpeechBubble
- **Gamificação:** ProgressBar, RankingRow, TrophyShelf, Celebration
- **Feedback e camadas:** Toast, Dialog, BottomSheet, EmptyState, Skeleton

## 📱 Padrões

Telas montadas com os componentes: Toca, Estudos, Liga, Mimos, Perfil e Boas-vindas. A Toca aparece em quatro estados: com conteúdo, vazia, carregando e em comemoração.

## ♿ Acessibilidade

- Contraste mínimo de 4.5:1 para texto (3:1 para texto grande), nos dois temas
- Área de toque de pelo menos 44 × 44px
- Foco visível de 3px
- Informação nunca transmitida só por cor

## 🗂️ Como navegar no arquivo

1. **Comece aqui:** princípios e guia de uso
2. **Fundações:** cor, tipografia, espaçamento e demais bases
3. **Ilustrações:** a coelha, cenários e troféus
4. **Componentes:** uma página para cada um
5. **Padrões:** as telas montadas
6. **Changelog:** histórico de versões
7. **Portfólio · mockups:** apresentação visual do app

## 🛠️ Ferramenta

Figma (variáveis, estilos, componentes e variantes).
