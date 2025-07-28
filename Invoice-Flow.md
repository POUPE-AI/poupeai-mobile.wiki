# Fluxo de Faturas (Invoice Flow)

## O que são Faturas?
Faturas são registros mensais das despesas realizadas com um cartão de crédito. Cada fatura agrupa todas as transações feitas em determinado período, permitindo ao usuário visualizar, pagar e acompanhar o histórico de gastos e pagamentos.

## Relação com Cartão de Crédito
Cada fatura está vinculada a um cartão de crédito específico. O fechamento da fatura ocorre conforme a data de fechamento do cartão, e o pagamento é realizado por meio de uma conta bancária cadastrada.

## Como funciona o fluxo de faturas?
O fluxo é composto por:
- **service-invoice**: Serviço responsável por buscar, pagar e gerenciar faturas via API.
- **types-invoice**: Tipos e interfaces que definem a estrutura das faturas.
- **component-invoice**: Componentes visuais que exibem e manipulam faturas na interface.

### Estrutura dos Tipos
Arquivo: `src/types/invoices.ts`
```typescript
export interface Invoice {
  id: number;
  credit_card: number;
  bank_account: number | null;
  amount_due: string;
  due_date: string;
  payment_date: string | null;
  status: 'open' | 'paid' | 'overdue';
  created_at: string;
  updated_at: string;
}
```

### Service-Invoice
Arquivo: `src/services/invoices.ts`
- Busca faturas por cartão de crédito
- Realiza pagamento de faturas
- Exemplo de uso:
```typescript
import { InvoicesService } from '@/services/invoices';
const faturas = await InvoicesService.getInvoicesByCreditCard(creditCardId);
```

### Componentes do Fluxo de Faturas

**Principais componentes:**
- `InvoiceListItem` (atoms): Item de lista de fatura
- `InvoiceModal` (molecules): Modal para visualizar/pagar fatura
- `InvoicesList` (screens): Tela principal de listagem e gerenciamento
- Hooks: `useInvoices`, `usePayInvoice`

**Exemplo de uso:**
```typescript
import { InvoiceListItem } from '@/components/atoms/InvoiceListItem';
import { InvoiceModal } from '@/components/molecules/InvoiceModal';
import { InvoicesList } from '@/components/screens/InvoicesList';
```

**Observação:**
O Modal é usado para visualização e pagamento, ListItem para exibição em listas e Hooks para integração com os serviços.

### Interface do Usuário
- Faturas aparecem em listas, dashboards e detalhes do cartão de crédito
- O usuário pode visualizar, pagar ou acompanhar o status das faturas
- Visualização de valor devido, status, data de vencimento e pagamento

### Integração
- Faturas vinculadas a cartões de crédito e contas bancárias
- Pagamento de fatura atualiza o saldo da conta bancária
- Dashboard: Cards e gráficos mostram resumo das faturas

### Temas
- O sistema de temas (claro/escuro) afeta a exibição
- Cores e estilos são dinâmicos conforme o tema

### Outras Informações
- Dados são persistidos e sincronizados via API
- O agrupamento por status facilita análises financeiras
- O serviço segue padrão de hooks e React Query para cache e atualização
- Validação de dados garante integridade das informações

## Manual de Uso
Veja como utilizar faturas no app:
1. Acesse o menu 'Cartões de Crédito'.
2. Selecione o cartão desejado para visualizar os detalhes.
3. Na tela de detalhes do cartão, localize a seção de faturas vinculadas.
4. Para marcar uma fatura como paga, selecione-a e toque em 'Marcar como Pago'. Escolha a conta bancária e confirme.
5. Para desmarcar o pagamento, selecione a fatura paga e toque em 'Desmarcar como Pago'.
6. Não é possível criar, editar ou excluir faturas manualmente; elas são geradas automaticamente pelo sistema conforme as transações do cartão.
7. Acompanhe o status da fatura (aberta, paga, vencida) e o histórico de pagamentos.

## Resumo
O fluxo de faturas permite ao usuário acompanhar e pagar suas despesas mensais do cartão de crédito, trazendo controle e praticidade para o dia a dia financeiro.
