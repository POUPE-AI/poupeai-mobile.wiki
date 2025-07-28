# Fluxo de Metas (Goal Flow)

## O que são Metas?
Metas são objetivos financeiros definidos pelo usuário, como juntar um valor específico até uma data. Cada meta possui nome, descrição, cor, valor alvo, saldo inicial, saldo atual, data alvo e status de conclusão.

## Como funciona o fluxo de metas?
O fluxo de metas é composto por:
- **service-goal**: Serviço responsável por buscar, criar, editar, excluir metas e registrar depósitos via API.
- **types-goal**: Tipos e interfaces que definem a estrutura das metas e depósitos.
- **component-goal**: Componentes visuais que exibem e manipulam metas na interface.

### Estrutura dos Tipos
Arquivo: `src/types/goals.ts`
```typescript
export interface Goal {
  id: number;
  name: string;
  description: string;
  color_hex: string;
  initial_balance: string;
  goal_amount: string;
  current_balance: number;
  percentage_completed: number;
  target_at: string;
  is_completed: boolean;
  completed_at: string | null;
}
```

### Service-Goal
Arquivo: `src/services/goals.ts`
- Busca todas as metas, por id
- Cria, edita e exclui metas
- Registra depósitos em metas
- Exemplo de uso:
```typescript
import { goalsService } from '@/services/goals';
const metas = await goalsService.getGoals();
```

### Componentes do Fluxo de Metas

**Principais componentes:**
- `GoalModal` (molecules): Modal para criar/editar metas
- `GoalDepositModal` (molecules): Modal para registrar depósitos em metas
- `GoalListItem` (molecules): Item de lista de meta
- `GoalsList` (screens): Tela principal de listagem e gerenciamento
- Hooks: `useGoals`, `useCreateGoal`, `useUpdateGoal`, `useDeleteGoal`, `useCreateGoalDeposit`

**Exemplo de uso:**
```typescript
import { GoalModal } from '@/components/molecules/GoalModal';
import { GoalDepositModal } from '@/components/molecules/GoalDepositModal';
import { GoalListItem } from '@/components/molecules/GoalListItem';
import { GoalsList } from '@/components/screens/GoalsList';
```

**Observação:**
O Modal é usado para criação/edição de metas e depósitos, ListItem para exibição em listas. Hooks facilitam integração com o serviço e atualização dos dados.

### Interface do Usuário
- Metas aparecem em listas, gráficos e dashboards
- O usuário pode criar novas metas, editar, excluir ou registrar depósitos
- Feedback visual do progresso da meta (percentual concluído, saldo atual)

### Integração
- Cada meta pode ser vinculada a depósitos e transações
- O progresso da meta é atualizado conforme depósitos realizados
- Dashboard: Cards e gráficos mostram resumo das metas

### Temas
- O sistema de temas (claro/escuro) afeta a exibição das metas
- Cores e estilos são dinâmicos conforme o tema

### Outras Informações
- Metas são persistidas e sincronizadas via API
- O agrupamento por status (concluída/ativa) facilita análises
- O serviço segue padrão de hooks e React Query para cache e atualização
- Validação de dados garante integridade das informações


## Manual de Uso
Veja como utilizar metas no app:
1. Acesse o menu 'Metas'.
2. Para criar uma nova meta, toque em '+ Nova Meta'.
3. Preencha os dados (nome, valor alvo, saldo inicial, data alvo, cor, etc) e salve.
4. Para editar, selecione uma meta e toque em 'Editar'.
5. Para excluir, selecione uma meta e toque em 'Excluir'.
6. Para registrar um depósito, selecione a meta e toque em 'Depositar'.
7. Acompanhe o progresso da meta em gráficos e listas.

## Resumo
O fluxo de metas permite ao usuário definir, acompanhar e conquistar objetivos financeiros, trazendo motivação e controle para o planejamento pessoal.
