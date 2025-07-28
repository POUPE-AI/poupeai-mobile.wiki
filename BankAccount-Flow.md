# Fluxo de Conta Bancária (Bank Account Flow)

## O que é Conta Bancária?
Conta bancária é uma entidade financeira que representa o saldo, histórico de movimentações e dados cadastrais do usuário no app. Permite controlar recebimentos, pagamentos, transferências e o saldo geral.

## Como funciona o fluxo de conta bancária?
O fluxo é composto por:
- **service-bank-account**: Serviço responsável por buscar, criar, editar, excluir contas bancárias via API.
- **types-bank-account**: Tipos e interfaces que definem a estrutura das contas.
- **component-bank-account**: Componentes visuais que exibem e manipulam contas na interface.

### Estrutura dos Tipos
Arquivo: `src/types/accounts.ts`
```typescript
export interface Account {
  id: number;
  name: string;
  description: string;
  initial_balance: string;
  current_balance: number;
  is_default: boolean;
  created_at: string;
  updated_at: string;
}
```

### Service-Bank-Account
Arquivo: `src/services/bankAccounts.ts`
- Busca todas as contas, por id
- Cria, edita e exclui contas
- Exemplo de uso:
```typescript
import { bankAccountsService } from '@/services/bankAccounts';
const accounts = await bankAccountsService.getBankAccounts();
```

### Componentes do Fluxo de Conta Bancária

**Principais componentes:**
- `BankAccountModal` (molecules): Modal para criar/editar conta
- `AccountListItem` (atoms): Item de lista de conta
- `AccountsList` (screens): Tela principal de listagem e gerenciamento
- Hooks: `useBankAccounts`, `useCreateBankAccount`, `useUpdateBankAccount`, `useDeleteBankAccount`

**Exemplo de uso:**
```typescript
import { BankAccountModal } from '@/components/molecules/BankAccountModal';
import { AccountListItem } from '@/components/atoms/AccountListItem';
import { AccountsList } from '@/components/screens/AccountsList';
```

**Observação:**
O Modal é usado para criação/edição, ListItem para exibição em listas e Hooks para integração com os serviços.

### Interface do Usuário
- Contas aparecem em listas, dashboards e formulários de transação/pagamento
- O usuário pode criar, editar ou excluir contas
- Visualização de saldo, histórico e dados cadastrais

### Integração
- Contas vinculadas a recebimentos, pagamentos, faturas e saldo geral
- Dashboard: Cards e gráficos mostram resumo das contas

### Temas
- O sistema de temas (claro/escuro) afeta a exibição
- Cores e estilos são dinâmicos conforme o tema

### Outras Informações
- Dados são persistidos e sincronizados via API
- O agrupamento por tipo facilita análises financeiras
- O serviço segue padrão de hooks e React Query para cache e atualização
- Validação de dados garante integridade das informações

## Manual de Uso
Veja como utilizar contas bancárias no app:
1. Acesse o menu 'Contas Bancárias'.
2. Para adicionar uma nova conta, toque em '+ Nova Conta'.
3. Preencha os dados (nome, descrição, saldo inicial, etc) e salve.
4. Para editar, selecione uma conta e toque em 'Editar'.
5. Para excluir, selecione uma conta e toque em 'Excluir'.
6. O saldo e histórico são atualizados automaticamente conforme movimentações e pagamentos.
7. Use contas bancárias para pagar faturas, receber transferências e visualizar o saldo geral.

## Resumo
O fluxo de conta bancária permite ao usuário gerenciar seus saldos, pagamentos e recebimentos, trazendo controle e praticidade para o dia a dia financeiro.
