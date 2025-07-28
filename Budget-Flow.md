
# Fluxo de Orçamentos (Budget Flow)

## O que são Orçamentos?
Orçamentos são limites financeiros definidos pelo usuário para controlar gastos em categorias específicas. Cada orçamento possui nome, valor, categoria vinculada e perfil do usuário.

## Como funciona o fluxo de orçamentos?
O fluxo de orçamentos é composto por:
- **service-budget**: Serviço responsável por buscar, criar, editar e excluir orçamentos via API.
- **types-budget**: Tipos e interfaces que definem a estrutura dos orçamentos.
- **component-budget**: Componentes visuais que exibem e manipulam orçamentos na interface.

### Estrutura dos Tipos
Arquivo: `src/types/budgets.ts`
```typescript
export interface Budget {
  id: number;
  category: number;
  profile: string;
  name: string;
  amount: string;
  actual_amount: number;
  created_at: string;
  updated_at: string;
}
```

### Service-Budget
Arquivo: `src/services/budgets.ts`
- Busca todos os orçamentos, por categoria, por id
- Cria, edita e exclui orçamentos
- Exemplo de uso:
```typescript
import { budgetsService } from '@/services/budgets';
const orcamentos = await budgetsService.getBudgets();
```

### Componentes do Fluxo de Orçamentos

**Principais componentes:**
- `BudgetModal` (molecules): Modal para criar/editar orçamentos
- `BudgetListItem` (atoms): Item de lista de orçamento
- `BudgetsList` (screens): Tela principal de listagem e gerenciamento
- `BudgetProgress` (types): Feedback visual do progresso do orçamento
- `BudgetCard` (molecules): Card para visualização agregada do orçamento (se existir)
- `CategoryDropdown` (molecules): Dropdown para seleção de categoria
- Hooks: `useBudgets`, `useCreateBudget`, `useUpdateBudget`, `useDeleteBudget`

**Exemplo de uso:**
```typescript
import { BudgetModal } from '@/components/molecules/BudgetModal';
import { BudgetListItem } from '@/components/atoms/BudgetListItem';
import { BudgetsList } from '@/components/screens/BudgetsList';
```

**Observação:**
O Modal é o principal para criação/edição, enquanto o ListItem e Card são usados para visualização. O Dropdown auxilia na seleção de categoria ao criar/editar orçamentos.

### Interface do Usuário
- Orçamentos aparecem em listas, gráficos e dashboards
- O usuário pode criar novos orçamentos, editar ou excluir existentes
- Feedback visual do progresso do orçamento (quanto já foi gasto)

### Integração
- Cada orçamento está vinculado a uma categoria
- O progresso do orçamento é atualizado conforme as transações
- Alertas são exibidos quando o limite está próximo ou foi excedido
- Dashboard: Cards e gráficos mostram resumo dos orçamentos

### Temas
- O sistema de temas (claro/escuro) afeta a exibição dos orçamentos
- Cores e estilos são dinâmicos conforme o tema

### Outras Informações
- Orçamentos são persistidos e sincronizados via API
- O agrupamento por categoria facilita análises financeiras
- O serviço segue padrão de hooks e React Query para cache e atualização
- Validação de dados garante integridade das informações

## Manual de Uso
Veja como utilizar orçamentos no app:
1. Acesse o menu 'Orçamentos'.
2. Para criar um novo orçamento, toque em '+ Novo Orçamento'.
3. Preencha os dados (nome, valor, categoria) e salve.
4. Se a categoria desejada não existir, toque em 'Criar Nova Categoria' no campo de seleção de categoria, preencha os dados e salve. Depois selecione a nova categoria para o orçamento.
5. Para editar, selecione um orçamento e toque em 'Editar'.
6. Para excluir, selecione um orçamento e toque em 'Excluir'.
7. O progresso do orçamento é atualizado conforme as transações cadastradas.
8. Receba alertas quando estiver próximo ou exceder o limite definido.

## Resumo
O fluxo de orçamentos é central para o planejamento financeiro do usuário, permitindo controle, análise e prevenção de excessos em categorias específicas de forma visual e intuitiva.
