# Identidade visual — Zvision Automations

> Sistema visual "Volt". Dark-first, performance-branded.
> As skills de carrossel, proposta e post leem esse arquivo antes de criar qualquer visual.

---

## Cores

- **Fundo principal (body):** `#05080a` — void, near-black com leve cast azul
- **Cor de destaque / CTA:** `#c6f91f` — electric lime. A única cor saturada do sistema. Usada com parcimônia: logo, CTAs, estados ativos, linhas de gráfico
- **Texto principal:** `#ffffff` — headings, labels ativos, texto em CTA sobre fundo escuro
- **Texto corpo:** `rgba(255,255,255,0.7)` ≈ `#b3b3b3` — parágrafos, texto corrido
- **Texto muted:** `#94a3b8` — labels secundários, eixos, itens inativos
- **Fundo dashboard:** `#0b0f13` — superfície principal de painéis
- **Fundo card:** `#0e1216` — cards internos (pode usar 60% opacidade)
- **Fundo navbar:** `#000000` — preto puro no sticky header
- **Borda padrão:** `rgba(255,255,255,0.1)` ≈ `#1a1e22` — divisores estruturais
- **Borda sutil (card):** `rgba(255,255,255,0.05)` ≈ `#111518` — bordas internas
- **Glow accent (hover):** `rgba(198,249,31,0.15)` — sinal de interação, nunca ambiente
- **Cor proibida:** Qualquer fundo claro, qualquer cor saturada além do lime. Sem navy, sem roxo, sem laranja como accent.

---

## Tipografia

- **Títulos e destaques:** Geist, weight 300 (`font-light`), tracking `-0.05em`, line-height `1.1`
- **Corpo, subtítulos e botões:** Geist / Inter como fallback, weight 300 (corpo) ou 500 (botões/nav)
- **Peso do título:** 300 — ultra-light é a identidade tipográfica. Nunca usar 600 ou 700 em headlines
- **Botões e nav:** sempre uppercase + `tracking-wide` ou `tracking-widest`
- **Monospace:** reservado exclusivamente para readouts técnicos, eixos de gráfico, valores numéricos

---

## Estilo geral

Dark-first. Void background. Um único accent color (electric lime) que aparece só em momentos de decisão. Bordas sempre dashed (`border-dashed`) — essa é a assinatura visual do sistema, não um detalhe. Profundidade por camadas de background, não por gradientes dentro de componentes. Glow (`box-shadow` lime) só em hover/active — nunca como decoração ambiente.

Vibe: dashboard de trading + sistema operacional real-time. Precisão, não calor.

---

## Elementos-chave

- Bordas: `border-dashed` em todas as divisões estruturais — header, seções, containers de CTA, nav
- Border-radius dos cards: `8px` (`rounded-lg`)
- Botões: radius `2px` (`rounded-sm`) — quase quadrado, nunca pill
- Sombras: flat na maioria. A janela do dashboard usa shadow cinematic 6 camadas. Glow lime só no hover.
- Grid: 12 colunas (`grid-cols-12`), container max `1536px`
- Reveal animation: `opacity 0 + translateY(20px) + blur(8px)` → resolved, `cubic-bezier(0.2, 0.8, 0.2, 1)` 800ms

---

## O que NUNCA fazer

- Usar `#c6f91f` como fundo de área grande — é cor de sinal, não cor de marca em massa
- `border-solid` em divisores estruturais — destrói a assinatura grid-paper
- `border-radius` arredondado em botões (pill shape) — off-brand
- Geist weight 600 ou 700 em headlines
- `backdrop-filter: blur()` em cards ou badges — reservado para navbar e janela do dashboard
- Emojis, gradientes coloridos, sombras em tons diferentes de preto ou lime

---

## Logo

- **Arquivo:** `identidade/logo.png` ou `identidade/logo.svg` *(confirmar disponibilidade)*
- **Versão pra fundo escuro:** usar sobre `#05080a` ou `#000000`
- **Onde usar:** slide final do carrossel (CTA), header de propostas, apresentações
- **Tamanho sugerido:** largura entre 120–200px nos HTMLs

---

## Paleta de referência rápida (para skills)

| Token | Valor |
|---|---|
| Brand accent | `#c6f91f` |
| Page bg | `#05080a` |
| Dashboard bg | `#0b0f13` |
| Card bg | `#0e1216` |
| Navbar bg | `#000000` |
| Text primary | `#ffffff` |
| Text body | `#b3b3b3` |
| Text muted | `#94a3b8` |
| Border standard | `rgba(255,255,255,0.1)` |
| Border subtle | `rgba(255,255,255,0.05)` |
| Glow hover | `rgba(198,249,31,0.15)` |
| Font display | Geist 300, -0.05em tracking |
| Font label/btn | Geist 500, uppercase, tracking-wide |
