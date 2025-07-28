# Componentes - Molecules

## Visão Geral

Os componentes Molecules combinam atoms para formar elementos de interface mais complexos. Eles representam funcionalidades específicas e são compostos por múltiplos atoms trabalhando em conjunto.

## Header

### Funcionalidade
Cabeçalho principal da aplicação com navegação e ações contextuais.

### Props Interface
```typescript
interface HeaderProps {
  title: string;
  showBackButton?: boolean;
  showMenuButton?: boolean;
  onBackPress?: () => void;
  onMenuPress?: () => void;
  rightActions?: HeaderAction[];
  backgroundColor?: string;
  textColor?: string;
}

interface HeaderAction {
  icon: string;
  onPress: () => void;
  disabled?: boolean;
  badge?: number | string;
}
```

### Exemplo de Uso
```typescript
<Header
  title="Transações"
  showBackButton
  onBackPress={() => router.back()}
  rightActions={[
    {
      icon: "filter",
      onPress: openFilterModal,
    },
    {
      icon: "search",
      onPress: openSearchModal,
    }
  ]}
/>
```

### Implementação
```typescript
export const Header = ({
  title,
  showBackButton = false,
  showMenuButton = false,
  onBackPress,
  onMenuPress,
  rightActions = [],
  backgroundColor,
  textColor,
}: HeaderProps) => {
  const { theme } = useTheme();
  const style = styles(theme);
  
  return (
    <View style={[style.container, backgroundColor && { backgroundColor }]}>
      <View style={style.leftSection}>
        {showBackButton && (
          <TouchableOpacity onPress={onBackPress} style={style.iconButton}>
            <Ionicons 
              name="arrow-back" 
              size={24} 
              color={textColor || colors.theme[theme].text} 
            />
          </TouchableOpacity>
        )}
        {showMenuButton && (
          <TouchableOpacity onPress={onMenuPress} style={style.iconButton}>
            <Ionicons 
              name="menu" 
              size={24} 
              color={textColor || colors.theme[theme].text} 
            />
          </TouchableOpacity>
        )}
      </View>
      
      <View style={style.centerSection}>
        <Text 
          variant="h3" 
          style={[style.title, textColor && { color: textColor }]}
          numberOfLines={1}
        >
          {title}
        </Text>
      </View>
      
      <View style={style.rightSection}>
        {rightActions.map((action, index) => (
          <TouchableOpacity
            key={index}
            onPress={action.onPress}
            style={style.iconButton}
            disabled={action.disabled}
          >
            <Ionicons
              name={action.icon}
              size={24}
              color={textColor || colors.theme[theme].text}
            />
            {action.badge && (
              <View style={style.badge}>
                <Text variant="caption" style={style.badgeText}>
                  {action.badge}
                </Text>
              </View>
            )}
          </TouchableOpacity>
        ))}
      </View>
    </View>
  );
};
```

## TransactionsList

### Funcionalidade
Lista de transações com agrupamento por data e funcionalidades de busca e filtro.

### Props Interface
```typescript
interface TransactionsListProps {
  transactions: Transaction[];
  onTransactionPress: (transaction: Transaction) => void;
  onTransactionLongPress?: (transaction: Transaction) => void;
  loading?: boolean;
  refreshing?: boolean;
  onRefresh?: () => void;
  onLoadMore?: () => void;
  showFilters?: boolean;
  filters?: TransactionFilters;
  onFiltersChange?: (filters: TransactionFilters) => void;
}
```

### Implementação com SectionList
```typescript
export const TransactionsList = ({
  transactions,
  onTransactionPress,
  onTransactionLongPress,
  loading = false,
  refreshing = false,
  onRefresh,
  onLoadMore,
  showFilters = false,
  filters,
  onFiltersChange,
}: TransactionsListProps) => {
  const { theme } = useTheme();
  const style = styles(theme);
  
  // Agrupar transações por data
  const groupedTransactions = useMemo(() => {
    return groupTransactionsByDate(transactions);
  }, [transactions]);
  
  const renderSectionHeader = ({ section }: { section: TransactionSection }) => (
    <TransactionsSeparator
      title={section.title}
      amount={section.data.reduce((sum, t) => sum + t.amount, 0)}
      showAmount
    />
  );
  
  const renderTransaction = ({ item }: { item: Transaction }) => (
    <TransactionsListItem
      transaction={item}
      onPress={onTransactionPress}
      onLongPress={onTransactionLongPress}
      showCategory
      showAccount
    />
  );
  
  const renderEmptyState = () => (
    <View style={style.emptyState}>
      <Ionicons name="document-outline" size={64} color={colors.gray[400]} />
      <Text variant="h4" style={style.emptyTitle}>
        Nenhuma transação encontrada
      </Text>
      <Text variant="body" style={style.emptyDescription}>
        Adicione sua primeira transação para começar a gerenciar suas finanças.
      </Text>
      <Button
        title="Adicionar Transação"
        variant="primary"
        onPress={() => router.push('/transactions/new')}
        style={style.emptyButton}
      />
    </View>
  );
  
  if (loading && !refreshing && transactions.length === 0) {
    return (
      <View style={style.loadingContainer}>
        <ActivityIndicator size="large" color={colors.primary[500]} />
        <Text variant="body" style={style.loadingText}>
          Carregando transações...
        </Text>
      </View>
    );
  }
  
  return (
    <View style={style.container}>
      {showFilters && (
        <TransactionsFilters
          filters={filters}
          onFiltersChange={onFiltersChange}
        />
      )}
      
      <SectionList
        sections={groupedTransactions}
        keyExtractor={(item) => item.id}
        renderItem={renderTransaction}
        renderSectionHeader={renderSectionHeader}
        refreshControl={
          <RefreshControl
            refreshing={refreshing}
            onRefresh={onRefresh}
            colors={[colors.primary[500]]}
            tintColor={colors.primary[500]}
          />
        }
        onEndReached={onLoadMore}
        onEndReachedThreshold={0.1}
        ListEmptyComponent={renderEmptyState}
        showsVerticalScrollIndicator={false}
        stickySectionHeadersEnabled={false}
      />
    </View>
  );
};
```

## BudgetModal

### Funcionalidade
Modal para criação e edição de orçamentos com validação de formulário.

### Props Interface
```typescript
interface BudgetModalProps {
  visible: boolean;
  onClose: () => void;
  budget?: Budget;
  onSave: (data: BudgetFormData) => Promise<void>;
}

interface BudgetFormData {
  name: string;
  amount: number;
  category: string;
  startDate: string;
  endDate: string;
  description?: string;
}
```

### Implementação com Validação
```typescript
export const BudgetModal = ({ visible, onClose, budget, onSave }: BudgetModalProps) => {
  const { theme } = useTheme();
  const style = styles(theme);
  
  const [formData, setFormData] = useState<BudgetFormData>({
    name: budget?.name || '',
    amount: budget?.amount || 0,
    category: budget?.category?.id || '',
    startDate: budget?.start_date || format(new Date(), 'yyyy-MM-dd'),
    endDate: budget?.end_date || format(addMonths(new Date(), 1), 'yyyy-MM-dd'),
    description: budget?.description || '',
  });
  
  const [errors, setErrors] = useState<Partial<BudgetFormData>>({});
  const [loading, setLoading] = useState(false);
  
  const { data: categories } = useCategories();
  
  const validateForm = (): boolean => {
    const newErrors: Partial<BudgetFormData> = {};
    
    if (!formData.name.trim()) {
      newErrors.name = 'Nome é obrigatório';
    }
    
    if (formData.amount <= 0) {
      newErrors.amount = 'Valor deve ser maior que zero';
    }
    
    if (!formData.category) {
      newErrors.category = 'Categoria é obrigatória';
    }
    
    if (new Date(formData.endDate) <= new Date(formData.startDate)) {
      newErrors.endDate = 'Data final deve ser posterior à data inicial';
    }
    
    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };
  
  const handleSave = async () => {
    if (!validateForm()) return;
    
    setLoading(true);
    try {
      await onSave(formData);
      onClose();
    } catch (error) {
      // Error handling is done by the parent component
    } finally {
      setLoading(false);
    }
  };
  
  return (
    <ModalContainer
      visible={visible}
      onClose={onClose}
      size="large"
      closeOnBackdrop={false}
    >
      <ModalHeader
        title={budget ? 'Editar Orçamento' : 'Novo Orçamento'}
        onClose={onClose}
        rightAction={{
          text: 'Salvar',
          onPress: handleSave,
          disabled: loading,
        }}
      />
      
      <ScrollView style={style.content} showsVerticalScrollIndicator={false}>
        <FormField
          label="Nome do Orçamento"
          value={formData.name}
          onChangeText={(text) => setFormData(prev => ({ ...prev, name: text }))}
          placeholder="Ex: Alimentação mensal"
          error={errors.name}
          required
        />
        
        <FormField
          label="Valor"
          type="currency"
          value={formData.amount.toString()}
          onChangeText={(text) => setFormData(prev => ({ ...prev, amount: parseFloat(text) || 0 }))}
          placeholder="R$ 0,00"
          error={errors.amount}
          required
        />
        
        <CategoryDropdown
          label="Categoria"
          categories={categories?.results || []}
          selectedCategory={formData.category}
          onSelect={(categoryId) => setFormData(prev => ({ ...prev, category: categoryId }))}
          error={errors.category}
          required
        />
        
        <View style={style.dateRow}>
          <View style={style.dateField}>
            <FormField
              label="Data Inicial"
              type="date"
              value={formData.startDate}
              onChangeText={(date) => setFormData(prev => ({ ...prev, startDate: date }))}
              placeholder="dd/mm/aaaa"
              required
            />
          </View>
          
          <View style={style.dateField}>
            <FormField
              label="Data Final"
              type="date"
              value={formData.endDate}
              onChangeText={(date) => setFormData(prev => ({ ...prev, endDate: date }))}
              placeholder="dd/mm/aaaa"
              error={errors.endDate}
              required
            />
          </View>
        </View>
        
        <FormField
          label="Descrição"
          value={formData.description || ''}
          onChangeText={(text) => setFormData(prev => ({ ...prev, description: text }))}
          placeholder="Descrição opcional..."
          multiline
          numberOfLines={3}
        />
      </ScrollView>
    </ModalContainer>
  );
};
```

## CategoryModal

### Funcionalidade
Modal para criação e edição de categorias com seletor de cor.

### Props Interface
```typescript
interface CategoryModalProps {
  visible: boolean;
  onClose: () => void;
  category?: Category;
  onSave: (data: CategoryFormData) => Promise<void>;
}

interface CategoryFormData {
  name: string;
  color: string;
  icon: string;
  type: 'income' | 'expense';
  parent?: string;
}
```

## ColorPickerModal

### Funcionalidade
Modal para seleção de cores com paleta predefinida.

### Props Interface
```typescript
interface ColorPickerModalProps {
  visible: boolean;
  onClose: () => void;
  selectedColor: string;
  onColorSelect: (color: string) => void;
  colors?: string[];
}
```

### Implementação
```typescript
export const ColorPickerModal = ({
  visible,
  onClose,
  selectedColor,
  onColorSelect,
  colors: customColors,
}: ColorPickerModalProps) => {
  const { theme } = useTheme();
  const style = styles(theme);
  
  const defaultColors = [
    '#FF6B6B', '#4ECDC4', '#45B7D1', '#96CEB4', '#FFEAA7',
    '#DDA0DD', '#98D8C8', '#F7DC6F', '#BB8FCE', '#85C1E9',
    '#F8C471', '#82E0AA', '#F1948A', '#85C1E9', '#D7BDE2',
  ];
  
  const availableColors = customColors || defaultColors;
  
  const renderColorOption = (color: string, index: number) => (
    <TouchableOpacity
      key={index}
      style={[style.colorOption, { backgroundColor: color }]}
      onPress={() => {
        onColorSelect(color);
        onClose();
      }}
    >
      {selectedColor === color && (
        <Ionicons name="checkmark" size={20} color="white" />
      )}
    </TouchableOpacity>
  );
  
  return (
    <ModalContainer
      visible={visible}
      onClose={onClose}
      title="Escolher Cor"
      size="medium"
    >
      <View style={style.colorGrid}>
        {availableColors.map(renderColorOption)}
      </View>
    </ModalContainer>
  );
};
```

## CategoryDropdown

### Funcionalidade
Dropdown especializado para seleção de categorias com hierarquia visual.

### Props Interface
```typescript
interface CategoryDropdownProps {
  label: string;
  categories: Category[];
  selectedCategory?: string;
  onSelect: (categoryId: string) => void;
  error?: string;
  required?: boolean;
  type?: 'income' | 'expense' | 'all';
}
```

### Implementação
```typescript
export const CategoryDropdown = ({
  label,
  categories,
  selectedCategory,
  onSelect,
  error,
  required = false,
  type = 'all',
}: CategoryDropdownProps) => {
  const { theme } = useTheme();
  const style = styles(theme);
  
  const filteredCategories = useMemo(() => {
    if (type === 'all') return categories;
    return categories.filter(category => category.type === type);
  }, [categories, type]);
  
  const selectedCategoryData = filteredCategories.find(cat => cat.id === selectedCategory);
  
  const renderCategoryItem = (category: Category) => (
    <View style={[style.categoryItem, { paddingLeft: 16 + (category.level * 16) }]}>
      <View style={[style.colorIndicator, { backgroundColor: category.color }]} />
      <Ionicons name={category.icon} size={16} color={colors.theme[theme].text} style={style.categoryIcon} />
      <Text variant="body" style={style.categoryName} numberOfLines={1}>
        {category.name}
      </Text>
      {category.subcategories_count > 0 && (
        <Text variant="caption" style={style.subcategoriesCount}>
          ({category.subcategories_count})
        </Text>
      )}
    </View>
  );
  
  return (
    <View style={style.container}>
      <Text variant="body" style={style.label}>
        {label}
        {required && <Text style={style.required}> *</Text>}
      </Text>
      
      <DropdownSelector
        data={filteredCategories}
        value={selectedCategoryData}
        onSelect={(category) => onSelect(category.id)}
        placeholder="Selecione uma categoria"
        searchable
        getItemLabel={(item) => item.name}
        getItemValue={(item) => item.id}
        renderItem={renderCategoryItem}
        error={error}
      />
    </View>
  );
};
```

## ConfirmDeleteModal

### Funcionalidade
Modal de confirmação para ações destrutivas.

### Props Interface
```typescript
interface ConfirmDeleteModalProps {
  visible: boolean;
  onClose: () => void;
  onConfirm: () => void;
  title?: string;
  message: string;
  confirmText?: string;
  cancelText?: string;
  loading?: boolean;
}
```

### Implementação
```typescript
export const ConfirmDeleteModal = ({
  visible,
  onClose,
  onConfirm,
  title = 'Confirmar exclusão',
  message,
  confirmText = 'Excluir',
  cancelText = 'Cancelar',
  loading = false,
}: ConfirmDeleteModalProps) => {
  const { theme } = useTheme();
  const style = styles(theme);
  
  return (
    <ModalContainer
      visible={visible}
      onClose={onClose}
      size="small"
      transparent
      closeOnBackdrop={!loading}
    >
      <View style={style.container}>
        <View style={style.iconContainer}>
          <Ionicons name="warning" size={48} color={colors.danger[500]} />
        </View>
        
        <Text variant="h3" style={style.title}>
          {title}
        </Text>
        
        <Text variant="body" style={style.message}>
          {message}
        </Text>
        
        <View style={style.buttonContainer}>
          <Button
            title={cancelText}
            variant="secondary"
            onPress={onClose}
            style={style.cancelButton}
            disabled={loading}
          />
          
          <Button
            title={confirmText}
            variant="danger"
            onPress={onConfirm}
            style={style.confirmButton}
            loading={loading}
          />
        </View>
      </View>
    </ModalContainer>
  );
};
```

## SettingsItem

### Funcionalidade
Item de configuração com diferentes tipos de controles.

### Props Interface
```typescript
interface SettingsItemProps {
  title: string;
  subtitle?: string;
  icon?: string;
  iconColor?: string;
  type?: 'navigation' | 'toggle' | 'action' | 'value';
  value?: boolean | string | number;
  onPress?: () => void;
  onToggle?: (value: boolean) => void;
  disabled?: boolean;
  badge?: string | number;
  chevron?: boolean;
}
```

### Implementação
```typescript
export const SettingsItem = ({
  title,
  subtitle,
  icon,
  iconColor,
  type = 'navigation',
  value,
  onPress,
  onToggle,
  disabled = false,
  badge,
  chevron = true,
}: SettingsItemProps) => {
  const { theme } = useTheme();
  const style = styles(theme);
  
  const renderRightContent = () => {
    switch (type) {
      case 'toggle':
        return (
          <Switch
            value={value as boolean}
            onValueChange={onToggle}
            trackColor={{
              false: colors.gray[300],
              true: colors.primary[500],
            }}
            thumbColor={colors.white}
            disabled={disabled}
          />
        );
      
      case 'value':
        return (
          <Text variant="body" style={style.valueText}>
            {value}
          </Text>
        );
      
      case 'action':
        return null;
      
      default:
        return chevron ? (
          <Ionicons
            name="chevron-forward"
            size={20}
            color={colors.gray[400]}
          />
        ) : null;
    }
  };
  
  return (
    <TouchableOpacity
      style={[style.container, disabled && style.disabled]}
      onPress={onPress}
      disabled={disabled || type === 'toggle'}
      activeOpacity={0.7}
    >
      <View style={style.leftContent}>
        {icon && (
          <View style={style.iconContainer}>
            <Ionicons
              name={icon}
              size={24}
              color={iconColor || colors.theme[theme].text}
            />
          </View>
        )}
        
        <View style={style.textContainer}>
          <View style={style.titleRow}>
            <Text variant="body" style={style.title} numberOfLines={1}>
              {title}
            </Text>
            {badge && (
              <View style={style.badge}>
                <Text variant="caption" style={style.badgeText}>
                  {badge}
                </Text>
              </View>
            )}
          </View>
          
          {subtitle && (
            <Text variant="caption" style={style.subtitle} numberOfLines={2}>
              {subtitle}
            </Text>
          )}
        </View>
      </View>
      
      <View style={style.rightContent}>
        {renderRightContent()}
      </View>
    </TouchableOpacity>
  );
};
```

## LoginSection

### Funcionalidade
Seção de login com formulário e opções de autenticação.

### Props Interface
```typescript
interface LoginSectionProps {
  onLogin: (credentials: LoginCredentials) => Promise<void>;
  loading?: boolean;
  error?: string;
}

interface LoginCredentials {
  username: string;
  password: string;
}
```

## LoginHeader

### Funcionalidade
Cabeçalho da tela de login com logo e boas-vindas.

### Props Interface
```typescript
interface LoginHeaderProps {
  title?: string;
  subtitle?: string;
  showLogo?: boolean;
}
```

## CustomDrawer

### Funcionalidade
Drawer de navegação customizado com perfil do usuário e menu.

### Props Interface
```typescript
interface CustomDrawerProps {
  state: DrawerNavigationState;
  navigation: DrawerNavigationHelpers;
  descriptors: DrawerDescriptorMap;
}
```

## CustomTabBar

### Funcionalidade
Barra de navegação por abas customizada.

### Props Interface
```typescript
interface CustomTabBarProps {
  state: TabNavigationState;
  navigation: TabNavigationHelpers;
  descriptors: TabDescriptorMap;
}
```

## Cards Informativos

### BalanceCard

#### Funcionalidade
Card exibindo saldo com gráfico de tendência.

#### Props Interface
```typescript
interface BalanceCardProps {
  title: string;
  balance: number;
  change: {
    amount: number;
    percentage: number;
    trend: 'up' | 'down' | 'neutral';
  };
  period: string;
}
```

### CategoriesCard

#### Funcionalidade
Card com resumo de gastos por categoria.

#### Props Interface
```typescript
interface CategoriesCardProps {
  categories: CategorySummary[];
  onViewAll: () => void;
}

interface CategorySummary {
  id: string;
  name: string;
  color: string;
  amount: number;
  percentage: number;
}
```

### EstimatedSavingsCard

#### Funcionalidade
Card exibindo economia estimada baseada nos orçamentos.

#### Props Interface
```typescript
interface EstimatedSavingsCardProps {
  currentSavings: number;
  estimatedSavings: number;
  period: string;
  onViewDetails: () => void;
}
```

## Lista de Metas

### GoalListItem

#### Funcionalidade
Item de lista para exibição de metas financeiras com progresso.

#### Props Interface
```typescript
interface GoalListItemProps {
  goal: Goal;
  onPress: (goal: Goal) => void;
  onEdit?: (goal: Goal) => void;
  showProgress?: boolean;
}
```

## FAQ

### FAQItem

#### Funcionalidade
Item de FAQ expansível com pergunta e resposta.

#### Props Interface
```typescript
interface FAQItemProps {
  question: string;
  answer: string;
  expanded?: boolean;
  onToggle?: () => void;
}
```

---

*Documentação atualizada em: Julho 2025*
