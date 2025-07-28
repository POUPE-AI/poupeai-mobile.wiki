# Componentes - Atoms

## Visão Geral

Os componentes Atoms são os menores elementos da interface, seguindo o padrão Atomic Design. Eles são reutilizáveis, altamente testáveis e servem como blocos de construção para componentes mais complexos.

## Estrutura dos Atoms

### Padrão de Organização

```
src/components/atoms/ComponentName/
├── index.tsx          # Componente principal
└── styles.ts         # Estilos theme-aware
```

### Padrão de Implementação

```typescript
// Estrutura base de um Atom
interface ComponentProps {
  // Props específicas do componente
}

export const ComponentName = (props: ComponentProps) => {
  const { theme } = useTheme();
  const style = styles(theme);
  
  return (
    <View style={style.container}>
      {/* JSX */}
    </View>
  );
};
```

## Button

### Funcionalidade
Botão reutilizável com diferentes variantes visuais e estados.

### Props Interface
```typescript
interface ButtonProps {
  title: string;
  onPress: () => void;
  variant?: 'primary' | 'secondary' | 'danger' | 'success';
  size?: 'small' | 'medium' | 'large';
  disabled?: boolean;
  loading?: boolean;
  icon?: string;
  iconPosition?: 'left' | 'right';
  fullWidth?: boolean;
}
```

### Variantes
- **Primary**: Botão principal com cor primária
- **Secondary**: Botão secundário com borda
- **Danger**: Botão para ações destrutivas
- **Success**: Botão para ações de confirmação

### Exemplo de Uso
```typescript
<Button
  title="Criar Orçamento"
  variant="primary"
  size="large"
  onPress={handleCreateBudget}
  loading={isCreating}
  icon="add"
  fullWidth
/>
```

### Implementação
```typescript
export const Button = ({
  title,
  onPress,
  variant = 'primary',
  size = 'medium',
  disabled = false,
  loading = false,
  icon,
  iconPosition = 'left',
  fullWidth = false,
}: ButtonProps) => {
  const { theme } = useTheme();
  const style = styles(theme);
  
  const buttonStyle = [
    style.base,
    style[variant],
    style[size],
    fullWidth && style.fullWidth,
    disabled && style.disabled,
  ];
  
  const textStyle = [
    style.text,
    style[`text${variant.charAt(0).toUpperCase() + variant.slice(1)}`],
    style[`text${size.charAt(0).toUpperCase() + size.slice(1)}`],
  ];
  
  return (
    <TouchableOpacity
      style={buttonStyle}
      onPress={onPress}
      disabled={disabled || loading}
      activeOpacity={0.8}
    >
      {loading ? (
        <ActivityIndicator
          size="small"
          color={variant === 'secondary' ? colors.primary[500] : colors.white}
        />
      ) : (
        <View style={style.content}>
          {icon && iconPosition === 'left' && (
            <Ionicons name={icon} size={16} color={textStyle[0]?.color} style={style.iconLeft} />
          )}
          <Text style={textStyle}>{title}</Text>
          {icon && iconPosition === 'right' && (
            <Ionicons name={icon} size={16} color={textStyle[0]?.color} style={style.iconRight} />
          )}
        </View>
      )}
    </TouchableOpacity>
  );
};
```

## Text

### Funcionalidade
Componente de texto tipado com variantes predefinidas para consistência visual.

### Props Interface
```typescript
interface TextProps {
  children: React.ReactNode;
  variant?: 'h1' | 'h2' | 'h3' | 'h4' | 'body' | 'caption' | 'overline';
  color?: string;
  align?: 'left' | 'center' | 'right' | 'justify';
  weight?: 'normal' | 'medium' | 'semibold' | 'bold';
  style?: TextStyle;
  numberOfLines?: number;
  onPress?: () => void;
}
```

### Variantes Tipográficas
- **h1**: Título principal (24px, bold)
- **h2**: Título secundário (20px, semibold)
- **h3**: Título terciário (18px, semibold)
- **h4**: Subtítulo (16px, medium)
- **body**: Texto corpo (14px, normal)
- **caption**: Texto pequeno (12px, normal)
- **overline**: Texto sobrelinha (10px, uppercase)

### Exemplo de Uso
```typescript
<Text variant="h2" weight="bold" align="center">
  Meus Orçamentos
</Text>
<Text variant="body" color={colors.gray[600]} numberOfLines={2}>
  Gerencie seus orçamentos mensais e acompanhe seus gastos.
</Text>
```

## FormField

### Funcionalidade
Campo de formulário com suporte a validação, máscaras e diferentes tipos de input.

### Props Interface
```typescript
interface FormFieldProps {
  label: string;
  value: string;
  onChangeText: (text: string) => void;
  placeholder?: string;
  error?: string;
  disabled?: boolean;
  required?: boolean;
  type?: 'text' | 'email' | 'password' | 'number' | 'currency' | 'phone';
  mask?: string;
  multiline?: boolean;
  numberOfLines?: number;
  leftIcon?: string;
  rightIcon?: string;
  onRightIconPress?: () => void;
}
```

### Tipos Suportados
- **text**: Texto padrão
- **email**: Email com validação
- **password**: Senha com toggle de visibilidade
- **number**: Apenas números
- **currency**: Valores monetários formatados
- **phone**: Telefone com máscara

### Exemplo de Uso
```typescript
<FormField
  label="Valor do Orçamento"
  type="currency"
  value={amount}
  onChangeText={setAmount}
  placeholder="R$ 0,00"
  error={errors.amount}
  required
  leftIcon="wallet"
/>
```

## ModalContainer

### Funcionalidade
Container base para modais com animações padronizadas e gestão de estado.

### Props Interface
```typescript
interface ModalContainerProps {
  visible: boolean;
  onClose: () => void;
  title?: string;
  children: React.ReactNode;
  animationType?: 'slide' | 'fade';
  transparent?: boolean;
  closeOnBackdrop?: boolean;
  size?: 'small' | 'medium' | 'large' | 'fullscreen';
}
```

### Exemplo de Uso
```typescript
<ModalContainer
  visible={isModalVisible}
  onClose={closeModal}
  title="Novo Orçamento"
  size="medium"
  closeOnBackdrop
>
  <BudgetForm onSubmit={handleSubmit} />
</ModalContainer>
```

## ModalHeader

### Funcionalidade
Cabeçalho padronizado para modais com título e botão de fechar.

### Props Interface
```typescript
interface ModalHeaderProps {
  title: string;
  onClose: () => void;
  showCloseButton?: boolean;
  leftAction?: {
    icon: string;
    onPress: () => void;
  };
  rightAction?: {
    text: string;
    onPress: () => void;
    disabled?: boolean;
  };
}
```

### Exemplo de Uso
```typescript
<ModalHeader
  title="Editar Orçamento"
  onClose={closeModal}
  rightAction={{
    text: "Salvar",
    onPress: handleSave,
    disabled: !isFormValid
  }}
/>
```

## DropdownSelector

### Funcionalidade
Seletor dropdown com busca e suporte a dados locais ou remotos.

### Props Interface
```typescript
interface DropdownSelectorProps<T> {
  data: T[];
  value?: T;
  onSelect: (item: T) => void;
  placeholder?: string;
  searchable?: boolean;
  searchPlaceholder?: string;
  renderItem?: (item: T) => React.ReactNode;
  getItemLabel: (item: T) => string;
  getItemValue: (item: T) => string;
  disabled?: boolean;
  error?: string;
  loading?: boolean;
}
```

### Exemplo de Uso
```typescript
<DropdownSelector
  data={categories}
  value={selectedCategory}
  onSelect={setSelectedCategory}
  placeholder="Selecione uma categoria"
  searchable
  getItemLabel={(item) => item.name}
  getItemValue={(item) => item.id}
  renderItem={(item) => (
    <View style={styles.categoryItem}>
      <View style={[styles.colorIndicator, { backgroundColor: item.color }]} />
      <Text>{item.name}</Text>
    </View>
  )}
/>
```

## TypeSelector

### Funcionalidade
Seletor de tipo com opções predefinidas (receita/despesa).

### Props Interface
```typescript
interface TypeSelectorProps {
  value: 'income' | 'expense';
  onChange: (type: 'income' | 'expense') => void;
  disabled?: boolean;
}
```

### Exemplo de Uso
```typescript
<TypeSelector
  value={transactionType}
  onChange={setTransactionType}
/>
```

## ActionButton

### Funcionalidade
Botão de ação flutuante (FAB) com animações e suporte a menu de ações.

### Props Interface
```typescript
interface ActionButtonProps {
  onPress: () => void;
  icon?: string;
  color?: string;
  size?: 'small' | 'medium' | 'large';
  position?: 'bottom-right' | 'bottom-left' | 'bottom-center';
  actions?: ActionItem[];
  disabled?: boolean;
}

interface ActionItem {
  icon: string;
  label: string;
  onPress: () => void;
  color?: string;
}
```

### Exemplo de Uso
```typescript
<ActionButton
  icon="add"
  position="bottom-right"
  actions={[
    {
      icon: "wallet",
      label: "Nova Transação",
      onPress: () => router.push('/transactions/new')
    },
    {
      icon: "clipboard",
      label: "Novo Orçamento",
      onPress: () => router.push('/budgets/new')
    }
  ]}
/>
```

## AddButtonMenu

### Funcionalidade
Menu de botões de adição com animações expandíveis.

### Props Interface
```typescript
interface AddButtonMenuProps {
  options: MenuOption[];
  position?: 'bottom-right' | 'bottom-center';
  size?: 'small' | 'medium' | 'large';
}

interface MenuOption {
  id: string;
  label: string;
  icon: string;
  color?: string;
  onPress: () => void;
}
```

## BalanceCard

### Funcionalidade
Card para exibição de saldo com formatação monetária e indicadores visuais.

### Props Interface
```typescript
interface BalanceCardProps {
  title: string;
  amount: number;
  currency?: string;
  trend?: {
    value: number;
    type: 'increase' | 'decrease';
    period: string;
  };
  color?: string;
  size?: 'small' | 'medium' | 'large';
  onPress?: () => void;
}
```

### Exemplo de Uso
```typescript
<BalanceCard
  title="Saldo Atual"
  amount={2500.00}
  currency="BRL"
  trend={{
    value: 12.5,
    type: 'increase',
    period: 'este mês'
  }}
  color={colors.success[500]}
  onPress={() => router.push('/accounts')}
/>
```

## ThemeToggleButton

### Funcionalidade
Botão para alternar entre temas claro e escuro.

### Props Interface
```typescript
interface ThemeToggleButtonProps {
  size?: 'small' | 'medium' | 'large';
  showLabel?: boolean;
}
```

### Implementação
```typescript
export const ThemeToggleButton = ({ size = 'medium', showLabel = false }: ThemeToggleButtonProps) => {
  const { theme, themeMode, setThemeMode } = useTheme();
  const style = styles(theme);
  
  const toggleTheme = () => {
    const nextMode = themeMode === 'light' ? 'dark' : 'light';
    setThemeMode(nextMode);
  };
  
  return (
    <TouchableOpacity style={style.container} onPress={toggleTheme}>
      <Ionicons
        name={theme === 'light' ? 'moon-outline' : 'sunny-outline'}
        size={size === 'small' ? 16 : size === 'large' ? 24 : 20}
        color={colors.theme[theme].text}
      />
      {showLabel && (
        <Text style={style.label}>
          {theme === 'light' ? 'Modo Escuro' : 'Modo Claro'}
        </Text>
      )}
    </TouchableOpacity>
  );
};
```

## ThemeDropdown

### Funcionalidade
Dropdown para seleção de tema (claro/escuro/sistema).

### Props Interface
```typescript
interface ThemeDropdownProps {
  showLabel?: boolean;
}
```

### Opções Disponíveis
- **light**: Tema claro
- **dark**: Tema escuro  
- **system**: Seguir configuração do sistema

## Chart Components

### BarChart

#### Funcionalidade
Gráfico de barras para visualização de dados financeiros.

#### Props Interface
```typescript
interface BarChartProps {
  data: ChartDataPoint[];
  height?: number;
  showValues?: boolean;
  color?: string;
  animated?: boolean;
}

interface ChartDataPoint {
  label: string;
  value: number;
  color?: string;
}
```

### LineChart

#### Funcionalidade
Gráfico de linha para tendências ao longo do tempo.

#### Props Interface
```typescript
interface LineChartProps {
  data: ChartDataPoint[];
  height?: number;
  showDots?: boolean;
  color?: string;
  fillArea?: boolean;
  animated?: boolean;
}
```

## List Item Components

### TransactionsListItem

#### Funcionalidade
Item de lista para exibição individual de transações.

#### Props Interface
```typescript
interface TransactionsListItemProps {
  transaction: Transaction;
  onPress: (transaction: Transaction) => void;
  onLongPress?: (transaction: Transaction) => void;
  showCategory?: boolean;
  showAccount?: boolean;
}
```

### BudgetListItem

#### Funcionalidade
Item de lista para exibição de orçamentos com progresso.

#### Props Interface
```typescript
interface BudgetListItemProps {
  budget: Budget;
  onPress: (budget: Budget) => void;
  onEdit?: (budget: Budget) => void;
  onDelete?: (budget: Budget) => void;
  showProgress?: boolean;
}
```

### CategoryListItem

#### Funcionalidade
Item de lista para categorias com indicador de cor.

#### Props Interface
```typescript
interface CategoryListItemProps {
  category: Category;
  onPress: (category: Category) => void;
  onEdit?: (category: Category) => void;
  showSubcategoriesCount?: boolean;
  level?: number;
}
```

### AccountListItem

#### Funcionalidade
Item de lista para contas bancárias com saldo.

#### Props Interface
```typescript
interface AccountListItemProps {
  account: Account;
  onPress: (account: Account) => void;
  showBalance?: boolean;
  showLastTransaction?: boolean;
}
```

### CardListItem

#### Funcionalidade
Item de lista para cartões de crédito com limite e fatura.

#### Props Interface
```typescript
interface CardListItemProps {
  card: Card;
  onPress: (card: Card) => void;
  showLimit?: boolean;
  showDueDate?: boolean;
}
```

## Utility Components

### TransactionsSeparator

#### Funcionalidade
Separador de seções para listas de transações agrupadas por data.

#### Props Interface
```typescript
interface TransactionsSeparatorProps {
  title: string;
  amount?: number;
  showAmount?: boolean;
}
```

### CategoryFilterTag

#### Funcionalidade
Tag de filtro para categorias selecionadas.

#### Props Interface
```typescript
interface CategoryFilterTagProps {
  category: Category;
  onRemove: (category: Category) => void;
  removable?: boolean;
}
```

## Convenções de Estilo

### Theme-Aware Styles

Todos os atoms seguem o padrão de estilos theme-aware:

```typescript
export const styles = (theme: ThemeType) => StyleSheet.create({
  container: {
    backgroundColor: colors.theme[theme].surface,
    borderColor: colors.theme[theme].border,
  },
  text: {
    color: colors.theme[theme].text,
  },
  // ... outros estilos
});
```

### Responsive Design

```typescript
const { width } = Dimensions.get('window');

export const styles = (theme: ThemeType) => StyleSheet.create({
  container: {
    paddingHorizontal: width < 375 ? 12 : 16,
  },
  button: {
    minHeight: width < 375 ? 40 : 44,
  },
});
```

### Accessibility

Todos os atoms implementam propriedades de acessibilidade:

```typescript
<TouchableOpacity
  accessible
  accessibilityRole="button"
  accessibilityLabel={`Botão ${title}`}
  accessibilityHint="Toque duas vezes para ativar"
  accessibilityState={{ disabled }}
>
  {/* Conteúdo */}
</TouchableOpacity>
```

---

*Documentação atualizada em: Julho 2025*
