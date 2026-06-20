# Diretrizes de Design do AuraFinance (design.md)

Este documento define o sistema de design (Design System), paleta de cores, tipografia, espaçamentos e comportamentos visuais que o agente de IA deve seguir rigorosamente ao criar a interface do **AuraFinance**.

---

## 1. Conceito Estético: Dark Glassmorphism
O AuraFinance utiliza um estilo visual moderno baseado em **Glassmorphism** (efeito de vidro fosco) sobreposto a um fundo escuro e profundo, com elementos que emitem brilhos sutis (glow) usando gradientes de cores vibrantes. 

O objetivo é passar uma sensação de sofisticação, tecnologia avançada e serenidade.

---

## 2. Paleta de Cores (Cores Curadas)

### Cores de Fundo (Backgrounds)
- **Fundo Principal (Canvas):** `#090A0F` (Preto azulado profundo).
- **Fundo de Cards e Painéis (Glass):** `rgba(18, 20, 32, 0.6)` com `backdrop-filter: blur(16px)` e borda fina de `rgba(255, 255, 255, 0.07)`.
- **Fundo de Destaque/Sidebar:** `#0D0E16` (Cinza azulado escuro sólido).

### Cores de Ação e Destaques (Accents)
- **Principal (Primary):** Gradiente Linear da esquerda para a direita de `#7C3AED` (Roxo Violeta) para `#4F46E5` (Azul Índigo).
- **Secundário (Secondary):** `#6366F1` (Índigo Claro) ou `rgba(99, 102, 241, 0.15)` para fundos secundários.

### Cores Semânticas (Status)
- **Receitas (Sucesso/Ganhos):** `#10B981` (Verde Esmeralda vívido).
- **Despesas (Saídas):** `#F43F5E` (Rosa Coral/Rosa Vermelho vibrante).
- **Alertas / Limites de 80% a 99%:** `#F59E0B` (Amarelo Âmbar).
- **Estouro de Limite (Critíco):** `#EF4444` (Vermelho Alerta, com animação pulsar opcional).

### Cores de Texto (Typography Colors)
- **Texto Principal (Titles & Core Info):** `#F8FAFC` (Slate 50 - Branco suave).
- **Texto Secundário (Labels & Subtitles):** `#94A3B8` (Slate 400 - Cinza médio).
- **Texto Mudo (Placeholders & Dates):** `#475569` (Slate 600 - Cinza escuro).

---

## 3. Tipografia

O projeto deve importar e utilizar duas famílias de fontes do **Google Fonts** no ponto de entrada global (`index.html` ou `index.css`):
1. **Outfit:** Para títulos de páginas, grandes métricas e cabeçalhos de seções (`font-family: 'Outfit', sans-serif`). Ela traz o aspecto moderno e premium.
2. **Inter:** Para o corpo de texto, tabelas, formulários e listas (`font-family: 'Inter', sans-serif`). Garante máxima legibilidade.

### Escala Tipográfica:
- **Título de Página (H1):** `font-size: 1.875rem` (30px), peso `Bold` (700), fonte `Outfit`.
- **Cabeçalho de Seção/Cards (H2):** `font-size: 1.25rem` (20px), peso `SemiBold` (600), fonte `Outfit`.
- **Valores Monetários Principais:** `font-size: 2.25rem` (36px), peso `ExtraBold` (800), fonte `Outfit`.
- **Texto de Tabela/Lista:** `font-size: 0.875rem` (14px), peso `Medium` (500), fonte `Inter`.
- **Rótulos (Labels):** `font-size: 0.75rem` (12px), peso `SemiBold` (600), caixa alta (`uppercase`), fonte `Inter`, espaçamento de letras (`tracking-wider`).

---

## 4. Componentes Primitivos e Estados

### A. Botões (Buttons)
- **Botão Primário:**
  - Estilo: Fundo gradiente (Roxo para Índigo), texto branco (`#F8FAFC`). Bordas arredondadas (`rounded-lg`).
  - Estado `Hover`: O gradiente se torna levemente mais claro, sombra externa suave na cor roxa (`shadow-[0_0_15px_rgba(124,58,237,0.3)]`).
  - Estado `Active`: Redução discreta de escala (`active:scale-[0.97]`).
- **Botão Secundário:**
  - Estilo: Fundo transparente, borda fina `rgba(255,255,255,0.15)`, texto branco.
  - Estado `Hover`: Fundo preenchido levemente com `rgba(255,255,255,0.05)`.

### B. Campos de Entrada (Inputs)
- Estilo: Fundo escuro opaco (`#12131C`), borda fina `rgba(255,255,255,0.1)`, texto branco.
- Estado `Focus`: A borda muda para o roxo (`#7C3AED`), efeito de brilho suave na borda (`ring-2 ring-indigo-500/20`), transição de borda em 200ms.

### C. Cards de Informação (Dashboard Cards)
- Estilo: Efeito *glass* com borda superior decorada com gradiente linear muito sutil ou uma borda fina ao redor.
- Efeito dinâmico: Ao passar o mouse, o card se move ligeiramente para cima (`hover:-translate-y-1`) e a borda se torna ligeiramente mais acesa (`hover:border-white/20`).

---

## 5. Layout e Estrutura Responsiva
A aplicação deve usar um layout de duas colunas (Sidebar + Painel de Conteúdo Principal).

1. **Barra Lateral (Sidebar):**
   - Fixa à esquerda em telas desktop (`w-64`), contendo o logotipo (com gradiente), navegação principal e o widget do AI Advisor.
   - Um traço vertical brilhante na lateral esquerda do item selecionado indica a página ativa.
2. **Painel Central:**
   - Preenche o espaço restante (`flex-1`).
   - Usa grid do Tailwind CSS para adaptar dinamicamente o número de colunas:
     - Dashboard com 3 colunas de cards superiores em telas grandes, colapsando para 1 em mobile.
     - Gráficos ocupam metade da largura do dashboard em telas grandes (`lg:col-span-6`), ou largura inteira em telas pequenas.

---

## 6. Micro-animações e Transições
Para que a aplicação pareça viva e fluida, todas as interações devem ser acompanhadas de animações suaves:

- **Efeito de Transição Padrão:** Use `transition-all duration-300 ease-in-out` para hovers de botões, links e cards.
- **Entrada de Conteúdo (Fade-in):** As páginas ou seções recém-carregadas devem aparecer com um efeito suave de fade-in e subida (`opacity-0 translate-y-2` para `opacity-100 translate-y-0`).
- **Modais e Overlays:** O fundo preto transparente do modal deve aparecer com fade simples (`duration-200`), e a caixa de diálogo deve entrar de cima com escala progressiva (`scale-95` para `scale-100`).
- **Alerta de Estouro de Limites:** A barra de progresso em vermelho de categorias com orçamento estourado deve ter uma animação de pulsação de opacidade lenta (`animate-pulse` leve) quando ultrapassar 100%.
