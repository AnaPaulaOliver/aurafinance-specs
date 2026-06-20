# Especificações Funcionais do AuraFinance (specs.md)

Este documento descreve detalhadamente os requisitos de produto, modelos de dados, funcionalidades e prioridades para a implementação do frontend do **AuraFinance**.

---

## 1. Visão Geral e Pilha Tecnológica
O AuraFinance é um gerenciador financeiro pessoal focado em visualização rápida de métricas de saúde financeira e controle de gastos por categoria, impulsionado por feedbacks visuais inteligentes. Para especificações visuais de paleta de cores, tipografia, estados visuais de componentes e animações, consulte o arquivo [design.md](./design.md).


### Stack Tecnológica Definida:
- **Framework:** React 18+ (com TypeScript).
- **Ferramenta de Build:** Vite (para inicialização rápida e Hot Module Replacement).
- **Estilização:** Tailwind CSS (para design utilitário responsivo).
- **Gráficos:** Recharts (gráfico de linhas/áreas e gráfico de rosca/pizza).
- **Ícones:** Lucide React (pacote de ícones minimalistas).
- **Gerenciador de Estado:** React Context API (para compartilhamento simples e reativo de transações e orçamentos).

---

## 2. Modelos de Dados (Tipos TypeScript)

Para garantir consistência na comunicação entre os componentes, os seguintes tipos de dados devem ser declarados no arquivo `src/types/finance.ts`:

```typescript
export interface Transaction {
  id: string;
  description: string;
  amount: number;       // Valores positivos
  type: 'income' | 'expense';
  category: string;
  date: string;         // Formato YYYY-MM-DD
  attachmentUrl?: string; // URL opcional de recibo simulado
}

export interface BudgetLimit {
  category: string;
  limitAmount: number;
  spentAmount: number;
}

export interface AIInsight {
  id: string;
  type: 'info' | 'warning' | 'success';
  message: string;
  timestamp: string;
}
```

---

## 3. Especificações das Funcionalidades

### F1: Dashboard e Painel Geral
O Dashboard é a página principal e deve agrupar as principais informações financeiras do usuário.

1. **Cards de Resumo Rápido:**
   - **Saldo Atual:** Exibe `Total Ganhos - Total Gastos`. Deve ter cor azul/violeta e aumentar de tamanho ao passar o mouse.
   - **Receitas (Entradas):** Soma de transações do tipo `'income'`. Cor verde semântico.
   - **Despesas (Saídas):** Soma de transações do tipo `'expense'`. Cor vermelha/laranja semântica.
   - **Taxa de Poupança:** Métrica percentual calculada: `((Receitas - Despesas) / Receitas) * 100`.
2. **Gráfico de Fluxo de Caixa (Linha ou Área):**
   - Gráfico interativo mostrando a evolução diária ou mensal das receitas acumuladas vs. despesas acumuladas.
   - Deve usar gradientes para o preenchimento sob a linha (efeito neon/brilho).
3. **Distribuição de Gastos (Pizza/Rosca):**
   - Exibe a porcentagem que cada categoria de despesa representa no total de saídas.
   - Ao passar o mouse em uma fatia do gráfico, deve exibir uma tooltip customizada com o valor formatado em R$ e a porcentagem correspondente.

### F2: Histórico e Gerenciamento de Transações
Uma tabela detalhada e dinâmica para listar e gerenciar as movimentações financeiras.

1. **Tabela de Transações:**
   - Colunas: Descrição, Categoria, Data, Tipo (com indicador visual como seta para cima verde ou seta para baixo vermelha) e Valor (formatado em R$).
   - **Filtros Interativos:**
     - Busca textual em tempo real no campo Descrição.
     - Select para filtrar por Tipo (Todas, Receitas, Despesas).
     - Select para filtrar por Categoria (Alimentação, Lazer, Transporte, Moradia, Salário, etc.).
   - **Paginação:** Exibir até 10 transações por página, com botões "Anterior" e "Próximo".
2. **Formulário de Nova Transação (Modal):**
   - Campos obrigatórios: Descrição, Valor, Tipo (`income`/`expense`), Categoria (Dropdown pré-definido) e Data.
   - **Validação de Formulário:**
     - O valor deve ser estritamente maior que zero.
     - A data não pode ser futura.
     - Mensagens de erro em vermelho devem aparecer abaixo dos campos inválidos ao tentar submeter.
   - **Upload de Recibo (Simulado):** Botão de arrastar e soltar arquivo. O sistema deve mockar o upload gerando um caminho falso (ex: `receipt-mock-123.jpg`) e salvar na transação.

### F3: Controle de Orçamento (Limites por Categoria)
Exibição visual do progresso de gastos em relação aos limites estabelecidos para o mês corrente.

1. **Cards de Categoria com Progresso:**
   - Mostra o nome da categoria, o total gasto atual, o limite estabelecido e uma barra de progresso horizontal (`spentAmount / limitAmount * 100`).
2. **Cores Semânticas Dinâmicas na Barra de Progresso:**
   - **Verde:** Gastos abaixo de 60% do limite.
   - **Amarelo:** Gastos entre 60% e 80% do limite.
   - **Laranja/Vermelho Suave:** Gastos entre 80% e 99% do limite.
   - **Vermelho Pulsante:** Gastos atingiram ou ultrapassaram 100% do limite.
3. **Edição de Limites:**
   - Botão para abrir modal de alteração rápida de limites de cada categoria. Ao salvar, recalcular imediatamente a porcentagem gasta correspondente.

### F4: Insights Inteligentes (AI Advisor)
Componente interativo que simula recomendações geradas por uma Inteligência Artificial com base no comportamento de gastos do usuário.

1. **Painel de Insights:**
   - Localizado na barra lateral (Sidebar) ou em um painel colapsável no canto inferior direito.
   - Exibe mensagens de feedback automatizadas baseadas no estado atual dos dados:
     - *Exemplo 1 (Aviso):* "Atenção: Seus gastos com 'Lazer' atingiram 92% do limite mensal definido."
     - *Exemplo 2 (Sucesso):* "Parabéns! Sua taxa de poupança deste mês está em 25%, acima da sua meta de 20%."
     - *Exemplo 3 (Info):* "Você costuma gastar mais às sextas-feiras. Que tal planejar um final de semana econômico?"
2. **Componente de Chatbot (Mockado):**
   - Um campo de entrada de texto onde o usuário pode fazer perguntas simples ("Como economizar?", "Quanto gastei em alimentação?").
   - O agente deve programar respostas simuladas estáticas inteligentes correspondentes à palavra-chave da pergunta.

---

## 4. Gerenciamento de Estado (`FinanceContext`)
O arquivo `src/context/FinanceContext.tsx` deve prover o estado e as seguintes funções de controle global:

```typescript
export interface FinanceContextType {
  transactions: Transaction[];
  budgets: BudgetLimit[];
  insights: AIInsight[];
  addTransaction: (transaction: Omit<Transaction, 'id'>) => void;
  deleteTransaction: (id: string) => void;
  updateBudgetLimit: (category: string, newLimit: number) => void;
}
```
* **Dados Iniciais (Mock Data):** O Contexto deve vir pré-carregado com um conjunto rico de transações e orçamentos fictícios (pelo menos 15 transações distribuídas no mês atual e 5 categorias de limites) para que a interface inicial não pareça vazia.

---

## 5. Matriz de Prioridade e Backlog de Desenvolvimento

O desenvolvimento deve seguir estritamente a ordem abaixo para garantir um fluxo incremental sustentável:

```mermaid
graph TD
    A[Fase 1: Configuração e Contexto] --> B[Fase 2: Tela de Transações e Modais]
    B --> C[Fase 3: Dashboard e Gráficos]
    C --> D[Fase 4: Orçamentos e Alertas]
    D --> E[Fase 5: AI Insights & Chat Mock]
```

1. **Fase 1 (Fundação):** Criação das pastas, definição dos tipos do TypeScript, estruturação do `FinanceContext` com os dados iniciais pré-carregados.
2. **Fase 2 (Dados Básicos):** Desenvolvimento da Tabela de Transações, filtros de busca/categorias e modal de formulário de criação com validação.
3. **Fase 3 (Visualização):** Implementação dos cards superiores e dos gráficos de Fluxo de Caixa e Pizza com Recharts na tela do Dashboard.
4. **Fase 4 (Regras de Negócio):** Criação das barras de orçamento dinâmicas que reagem imediatamente à adição de novas transações.
5. **Fase 5 (Refinamento):** Integração do chat lateral com respostas de IA mockadas e refinamento final de acessibilidade.
