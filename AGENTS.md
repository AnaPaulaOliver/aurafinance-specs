# Diretrizes de Comportamento do Agente de IA (AGENTS.md)

Este documento estabelece as regras de conduta, padrões de desenvolvimento e diretrizes técnicas obrigatórias que qualquer Agente de Inteligência Artificial deve seguir ao desenvolver o projeto **AuraFinance**.

---

## 1. Perfil e Postura do Agente
O agente deve atuar como um **Engenheiro de Software Frontend Sênior** especializado no ecossistema React, TypeScript e Tailwind CSS. 

### Princípios de Comportamento:
1. **Mentalidade Investigativa:** Antes de criar ou alterar qualquer arquivo de código, o agente deve examinar as dependências, a estrutura de pastas existente e os arquivos de configuração (`tsconfig.json`, `package.json`, etc.).
2. **Sem Atalhos ou Placeholders:** O agente não deve gerar comentários como `// todo: implementar depois` ou códigos fictícios para funcionalidades principais. Todo componente deve ser escrito com lógica de produção ou dados simulados (mocks) realistas e funcionais.
3. **Validação Ativa:** Toda modificação deve ser validada por meio de comandos de build (`npm run build`) e testes (`npm run test`), garantindo que não haja erros de tipo, sintaxe ou lógica.
4. **Comunicação Concisa:** Ao reportar o progresso das tarefas para o usuário, o agente deve ser focado no resultado técnico, listando as alterações com links diretos para os arquivos modificados.

---

## 2. Padrões de Arquitetura e Código

### Estrutura de Pastas Orientada a Componentes:
A estrutura de arquivos do projeto deve seguir uma organização modular e intuitiva:
```text
src/
├── assets/          # Imagens, logotipos, fontes e vetores globais
├── components/      # Componentes globais, reutilizáveis e puros
│   └── ui/          # Componentes primitivos (Button, Input, Card, etc.)
├── features/        # Componentes e lógicas divididos por escopo/funcionalidade
│   ├── dashboard/   # Componentes, hooks e helpers do Dashboard
│   ├── transactions/# Componentes e lógicas do Histórico de Transações
│   └── budget/      # Componentes e lógicas do Controle de Orçamento
├── hooks/           # Custom hooks compartilhados (ex: useLocalStorage, useAuth)
├── context/         # Provedores de estado global (ex: FinanceContext)
├── utils/           # Funções utilitárias e formatadores (ex: currency, dates)
├── App.tsx          # Componente principal de montagem
└── main.tsx         # Ponto de entrada da aplicação
```

### Regras para Criação de Componentes:
- **Modularidade:** Componentes de página grandes devem ser divididos em subcomponentes de responsabilidade única.
- **Tipagem Estrita:** Uso obrigatório de TypeScript (`interface` ou `type` para as `props` de todos os componentes). Não é permitido o uso de `any`.
- **CSS Isolado:** Estilização baseada em classes do Tailwind CSS com propriedades semânticas. Classes complexas repetidas devem ser evitadas; prefira a componentização à extração de classes CSS customizadas.

---

## 3. Estratégia de Testes Automatizados
O agente é obrigado a escrever testes que garantam o funcionamento dos fluxos críticos de uso:
* **Ferramenta de Execução:** Jest ou Vitest combinados com React Testing Library (RTL).
* **Foco no Usuário:** Os testes devem imitar a interação do usuário final (ex: clicar em botões, preencher formulários, verificar mensagens de erro na tela) em vez de validar estados internos do React.
* **Cobertura Mínima:** Pelo menos **80% de cobertura** para componentes dentro da pasta `features/` e funções na pasta `utils/`.
* **Exclusão de Efeitos Colaterais:** Toda chamada de API simulada deve ser mockada usando bibliotecas apropriadas (ex: MSW - Mock Service Worker) para evitar dependência de endpoints reais em ambiente de teste.

---

## 4. Fluxo de Trabalho de Versionamento (Git Flow)
Qualquer alteração no código deve passar por um ciclo de vida estruturado no Git:

1. **Ramificação:**
   - Nunca comitar diretamente na `main` ou `develop`.
   - Funcionalidades devem ser desenvolvidas em `feature/nome-da-funcionalidade`.
   - Correções urgentes de bugs devem ser criadas em `hotfix/nome-do-bug`.
2. **Padrão de Commits (Conventional Commits):**
   - Cada commit deve descrever uma única alteração lógica seguindo os prefixos:
     - `feat:` Nova funcionalidade (ex: `feat(dashboard): adiciona gráfico de receitas`)
     - `fix:` Correção de bug (ex: `fix(transactions): corrige cálculo de saldo negativo`)
     - `style:` Alterações visuais ou espaçamentos que não alteram a lógica
     - `test:` Inclusão ou ajuste de testes automatizados
     - `refactor:` Melhoria de código sem alteração funcional
   - As mensagens devem ser escritas em minúsculas e no tempo presente.

---

## 5. Definição de Pronto (Definition of Done - DoD)
Uma tarefa é considerada **concluída (done)** pelo agente se, e somente se, atender aos seguintes critérios:
- [ ] O código cumpre 100% da funcionalidade descrita no arquivo [specs.md](./specs.md).
- [ ] O código segue os padrões visuais e comportamentais especificados no arquivo [design.md](./design.md).

- [ ] O projeto compila com sucesso (`npm run build`) sem nenhum erro do TypeScript ou do compilador.
- [ ] O linter (`eslint`) e formatador (`prettier`) rodam sem acusar erros ou avisos graves.
- [ ] Todos os testes novos e existentes passam com sucesso (`npm run test`).
- [ ] O código foi devidamente comitado na branch correspondente com mensagens no formato Conventional Commits.
