# Fluxo de Cartão de Crédito (Credit Card Flow)

## O que é Cartão de Crédito?
Cartão de crédito é um meio de pagamento que permite ao usuário realizar compras e pagamentos, gerenciar limites, acompanhar faturas e controlar gastos dentro do app. Cada cartão possui informações como nome, limite, datas de fechamento/vencimento, marca e status.

## Como funciona o fluxo de cartão de crédito?
O fluxo é composto por:
- **service-credit-card**: Serviço responsável por buscar, criar, editar, excluir cartões de crédito via API.
- **types-credit-card**: Tipos e interfaces que definem a estrutura dos cartões.
- **component-credit-card**: Componentes visuais que exibem e manipulam cartões na interface.

### Estrutura dos Tipos
Arquivo: `src/types/cards.ts`
```typescript
export interface Card {
  id: number;
  name: string;
  credit_limit: string;
  used_credit_limit: number;
  available_credit_limit: number;
  additional_info: string | null;
  closing_day: number;
  due_day: number;
  brand: string;
  brand_display: string;
  created_at: string;
  updated_at: string;
}
```

### Service-Credit-Card
Arquivo: `src/services/creditCards.ts`
- Busca todos os cartões, por id
- Cria, edita e exclui cartões
- Exemplo de uso:
```typescript
import { creditCardsService } from '@/services/creditCards';
const cards = await creditCardsService.getCreditCards();
```

### Componentes do Fluxo de Cartão de Crédito

**Principais componentes:**
- `CreditCardHeader` (molecules): Cabeçalho de detalhes do cartão
- `CreditCardDetails` (screens): Tela de detalhes do cartão
- `CreditCardListItem` (atoms): Item de lista de cartão
- Hooks: `useCreditCards`, `useCreateCreditCard`, `useUpdateCreditCard`, `useDeleteCreditCard`

**Exemplo de uso:**
```typescript
import { CreditCardHeader } from '@/components/molecules/CreditCardHeader';
import { CreditCardDetails } from '@/components/screens/CreditCardDetails';
import { CreditCardListItem } from '@/components/atoms/CreditCardListItem';
```

**Observação:**
O Header é usado para exibir detalhes, ListItem para exibição em listas e Hooks para integração com os serviços.

### Interface do Usuário
- Cartões aparecem em listas, dashboards e formulários de pagamento
- O usuário pode criar, editar ou excluir cartões
- Visualização de limites, faturas e histórico

### Integração
- Cartões vinculados a faturas, pagamentos e transações
- Dashboard: Cards e gráficos mostram resumo dos cartões

### Temas
- O sistema de temas (claro/escuro) afeta a exibição
- Cores e estilos são dinâmicos conforme o tema

### Outras Informações
- Dados são persistidos e sincronizados via API
- O agrupamento por tipo facilita análises financeiras
- O serviço segue padrão de hooks e React Query para cache e atualização
- Validação de dados garante integridade das informações

## Manual de Uso
Veja como utilizar cartões de crédito no app:
1. Acesse o menu 'Cartões de Crédito'.
2. Para adicionar um novo cartão, toque em '+ Novo Cartão'.
3. Preencha os dados (nome, limite, datas, marca, etc) e salve.
4. Para editar, selecione um cartão e toque em 'Editar'.
5. Para excluir, selecione um cartão e toque em 'Excluir'.
6. Visualize limites, faturas e histórico de transações do cartão.
7. Pague faturas vinculando uma conta bancária.

## Resumo
O fluxo de cartão de crédito permite ao usuário gerenciar seus meios de pagamento, visualizar limites, faturas e histórico, trazendo controle e praticidade para o dia a dia financeiro.
