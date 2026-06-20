# Estudo Dirigido: Spec Driven Development (SDD) - AuraFinance 🌌

Este repositório foi desenvolvido como parte de um **Estudo Dirigido** focado em **Spec Driven Development (SDD)** (Desenvolvimento Orientado a Especificações). 

O objetivo principal deste projeto não é a implementação do código fonte em si, mas a criação de especificações ricas e estruturadas em Markdown que permitam a um Agente de Inteligência Artificial (como Claude, GPT ou Gemini) compreender e desenvolver de forma autônoma uma aplicação frontend completa de alta fidelidade.

---

## 📱 Sobre o Projeto: AuraFinance
O **AuraFinance** é um Gerenciador Financeiro Pessoal Inteligente focado em visualização rápida de dados e controle de metas de gastos. O visual da aplicação segue a tendência estética moderna **Dark Glassmorphism** (efeitos de transparência semelhantes a vidro fosco sobre fundos escuros com detalhes vibrantes em neon).

### Funcionalidades principais especificadas:
1. **Painel Geral (Dashboard):** Gráficos interativos de fluxo de caixa e pizzas de distribuição de gastos por categoria.
2. **Gerenciamento de Transações:** Listagem de receitas e despesas com buscas, paginação e modais de criação com validação rígida.
3. **Controle de Orçamentos:** Barras de progresso dinâmicas por categoria com alertas visuais baseados na porcentagem consumida.
4. **Insights com IA (AI Advisor):** Sugestões de economia e chatbot simulado respondendo a perguntas do usuário.

---

## 🗂️ Estrutura do Repositório

O repositório é composto por três especificações principais que atuam em conjunto:

* 🤖 **[AGENTS.md](./AGENTS.md) (Regras do Agente):** Define o comportamento esperado da IA, fluxo de trabalho no Git (Git Flow), padronização de commits (Conventional Commits), regras de testes automatizados e o critério de *Definition of Done* (Definição de Pronto).
* 📝 **[specs.md](./specs.md) (Especificações Funcionais):** Detalha os requisitos de produto, modelos de dados (interfaces em TypeScript), lógica de gerenciamento de estado global e a ordem de prioridade de desenvolvimento (Backlog).
* 🎨 **[design.md](./design.md) (Especificações Visuais):** Define a identidade visual do projeto, contendo a paleta de cores curada, tipografia (Google Fonts), estados dos componentes (Hover, Active, Focus, Loading) e micro-animações do Tailwind CSS.

---

## 🚀 Como usar este repositório com um Agente de IA

Para utilizar estas especificações e instruir uma IA a construir o projeto, você pode usar o seguinte prompt inicial:

> *"Aja como um desenvolvedor front-end experiente. Eu possuo um repositório com especificações completas de um projeto chamado AuraFinance. Por favor, leia os arquivos `AGENTS.md` para entender suas diretrizes de comportamento e qualidade, `design.md` para as regras de estilo e identidade visual, e `specs.md` para as funcionalidades do produto. Em seguida, crie um plano de ação e comece a desenvolver a aplicação conforme a matriz de prioridades estabelecida no specs.md."*

---

## 🛠️ Como subir este projeto para o seu GitHub

Siga as etapas abaixo no terminal dentro desta pasta para criar seu repositório local e enviá-lo ao GitHub:

1. **Inicialize o Git localmente:**
   ```bash
   git init
   ```

2. **Adicione os arquivos ao palco de commits:**
   ```bash
   git add .
   ```

3. **Crie o commit inicial:**
   ```bash
   git commit -m "chore: commit inicial das especificacoes do aurafinance"
   ```

4. **Crie um repositório vazio no seu GitHub:**
   * Vá em [github.com/new](https://github.com/new).
   * Dê o nome de `aurafinance-specs` (ou outro de sua preferência) e crie como **Público**.

5. **Associe e envie os arquivos:**
   *(Substitua `seu-usuario` pelo seu nome de usuário real no GitHub)*
   ```bash
   git branch -M main
   git remote add origin https://github.com/seu-usuario/aurafinance-specs.git
   git push -u origin main
   ```
