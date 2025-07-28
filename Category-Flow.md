# Fluxo de Categorias (Category Flow)

## O que são Categorias?
Categorias são agrupadores utilizados para classificar transações financeiras em "Receitas" (income) e "Despesas" (expense). Cada categoria possui cor, nome, tipo e está vinculada ao perfil do usuário.

## Como funciona o fluxo de categorias?
O fluxo de categorias é composto por:
- **service-category**: Serviço responsável por buscar, criar, editar e excluir categorias via API.
- **types-category**: Tipos e interfaces que definem a estrutura das categorias.
- **component-category**: Componentes visuais que exibem e manipulam categorias na interface.

### Estrutura dos Tipos
Arquivo: `src/types/categories.ts`
```typescript
export type CategoryType = 'income' | 'expense';
export interface Category {
  id: string;
  name: string;
  color_hex: string;
  type: CategoryType;
  profile: string;
  created_at: string;
  updated_at: string;
}
```

### Service-Category
Arquivo: `src/services/categories.ts`
- Busca todas as categorias, por tipo, por id
- Cria, edita e exclui categorias
- Exemplo de uso:
```typescript
import { categoriesService } from '@/services/categories';
const categorias = await categoriesService.getCategories();
```

### Componentes do Fluxo de Categorias

**Principais componentes:**
- `CategoriesCard` (molecules): Card com gráfico de barras para resumo visual
- `CategoryListItem` (atoms): Item de lista de categoria
- `CategoryFilterTag` (atoms): Tag para filtrar categorias
- `CategoryModal` (molecules): Modal para criar/editar categoria
- `CategoriesList` (screens): Tela principal de listagem e gerenciamento
- `CategoryDropdown` (molecules): Dropdown para seleção de categoria
- Hooks: `useCategories`, `useCreateCategory`, `useUpdateCategory`, `useDeleteCategory`

**Exemplo de uso:**
```typescript
import { CategoriesCard } from '@/components/molecules/CategoriesCard';
import { CategoryListItem } from '@/components/atoms/CategoryListItem';
import { CategoryModal } from '@/components/molecules/CategoryModal';
import { CategoriesList } from '@/components/screens/CategoriesList';
```

**Observação:**
O Card é usado para visualização agregada (ex: gráfico de barras), o Modal para criação/edição, ListItem para exibição em listas e o Dropdown para seleção em formulários.

### Interface do Usuário
- As categorias aparecem em listas, gráficos e formulários de transação
- O usuário pode criar novas categorias, editar ou excluir existentes
- Cores ajudam na identificação rápida

### Integração
- Transações: Cada transação é vinculada a uma categoria
- Orçamentos: É possível definir limites por categoria
- Dashboard: Gráficos e cards mostram resumo por categoria

### Temas
- O sistema de temas (claro/escuro) afeta a exibição das categorias
- Cores são dinâmicas conforme o tema

### Outras Informações
- Categorias são persistidas e sincronizadas via API
- O agrupamento por tipo facilita análises financeiras
- O serviço segue padrão de hooks e React Query para cache e atualização

## Manual de Uso
Veja como utilizar categorias no app:
1. Acesse o menu 'Categorias'.
2. Para adicionar uma nova categoria, toque em '+ Nova Categoria'.
3. Preencha os dados (nome, cor, tipo) e salve.
4. Para editar, selecione uma categoria e toque em 'Editar'.
5. Para excluir, selecione uma categoria e toque em 'Excluir'.
6. Use categorias ao cadastrar transações para organizar receitas e despesas.
7. As categorias aparecem em gráficos, listas e relatórios para facilitar a análise financeira.

## Resumo
O fluxo de categorias é central para a organização financeira do usuário, permitindo classificação, análise e controle dos gastos e receitas de forma visual e intuitiva.
