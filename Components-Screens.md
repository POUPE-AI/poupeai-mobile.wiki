# Componentes - Screens

## Visão Geral

Os componentes Screens são as telas completas da aplicação, combinando molecules e atoms para formar interfaces funcionais. Cada screen representa uma funcionalidade específica da aplicação e gerencia seu próprio estado e navegação.

## Estrutura das Screens

### Padrão de Organização

```
src/components/screens/ScreenName/
├── index.tsx          # Componente principal
└── styles.ts         # Estilos theme-aware
```

### Padrão de Implementação

```typescript
interface ScreenProps {
  navigation: NavigationProp<any>;
  route: RouteProp<any, any>;
}

export const ScreenName = ({ navigation, route }: ScreenProps) => {
  const { theme } = useTheme();
  const style = styles(theme);
  
  return (
    <SafeAreaView style={style.container}>
      <Header title="Screen Title" />
      {/* Screen content */}
    </SafeAreaView>
  );
};
```

## Transactions Screen

### Funcionalidade
Tela principal de transações com lista, filtros e opções de criação.

### Features
- Lista de transações agrupadas por data
- Filtros por categoria, período e tipo
- Busca por descrição
- Pull-to-refresh e paginação
- Ações rápidas (editar, excluir)

### Implementação
```typescript
export const Transactions = () => {
  const { theme } = useTheme();
  const style = styles(theme);
  
  const [filters, setFilters] = useState<TransactionFilters>({
    dateRange: 'thisMonth',
    category: '',
    type: 'all',
    search: '',
  });
  
  const {
    data: transactionsData,
    isLoading,
    isRefetching,
    refetch,
    fetchNextPage,
    hasNextPage,
  } = useInfiniteTransactions(filters);
  
  const transactions = useMemo(() => {
    return transactionsData?.pages.flatMap(page => page.results) || [];
  }, [transactionsData]);
  
  const handleTransactionPress = (transaction: Transaction) => {
    router.push({
      pathname: '/transactions/[id]',
      params: { id: transaction.id },
    });
  };
  
  const handleTransactionLongPress = (transaction: Transaction) => {
    showTransactionActions(transaction);
  };
  
  const showTransactionActions = (transaction: Transaction) => {
    const actions = [
      {
        title: 'Editar',
        icon: 'create-outline',
        onPress: () => router.push({
          pathname: '/transactions/[id]/edit',
          params: { id: transaction.id },
        }),
      },
      {
        title: 'Duplicar',
        icon: 'copy-outline',
        onPress: () => duplicateTransaction(transaction),
      },
      {
        title: 'Excluir',
        icon: 'trash-outline',
        destructive: true,
        onPress: () => confirmDelete(transaction),
      },
    ];
    
    showActionSheet(actions);
  };
  
  return (
    <SafeAreaView style={style.container}>
      <Header
        title="Transações"
        rightActions={[
          {
            icon: 'search',
            onPress: () => setShowSearch(true),
          },
          {
            icon: 'filter',
            onPress: () => setShowFilters(true),
          },
        ]}
      />
      
      <TransactionsList
        transactions={transactions}
        onTransactionPress={handleTransactionPress}
        onTransactionLongPress={handleTransactionLongPress}
        loading={isLoading}
        refreshing={isRefetching}
        onRefresh={refetch}
        onLoadMore={() => hasNextPage && fetchNextPage()}
        showFilters
        filters={filters}
        onFiltersChange={setFilters}
      />
      
      <ActionButton
        icon="add"
        position="bottom-right"
        onPress={() => router.push('/transactions/new')}
      />
    </SafeAreaView>
  );
};
```

### Hooks Utilizados
- `useInfiniteTransactions`: Para busca paginada de transações
- `useDeleteTransaction`: Para exclusão de transações
- `useDuplicateTransaction`: Para duplicação de transações

## BudgetsList Screen

### Funcionalidade
Tela de listagem de orçamentos com progresso e estatísticas.

### Features
- Lista de orçamentos ativos e inativos
- Progresso visual de cada orçamento
- Criação e edição de orçamentos
- Estatísticas de gastos vs orçamento

### Implementação
```typescript
export const BudgetsList = () => {
  const { theme } = useTheme();
  const style = styles(theme);
  
  const [showModal, setShowModal] = useState(false);
  const [editingBudget, setEditingBudget] = useState<Budget | undefined>();
  
  const { data: budgets, isLoading } = useBudgets();
  const createBudgetMutation = useCreateBudget();
  const updateBudgetMutation = useUpdateBudget();
  
  const handleCreateBudget = async (data: BudgetFormData) => {
    await createBudgetMutation.mutateAsync(data);
    setShowModal(false);
  };
  
  const handleEditBudget = async (data: BudgetFormData) => {
    if (!editingBudget) return;
    
    await updateBudgetMutation.mutateAsync({
      id: editingBudget.id,
      data,
    });
    
    setEditingBudget(undefined);
    setShowModal(false);
  };
  
  const openEditModal = (budget: Budget) => {
    setEditingBudget(budget);
    setShowModal(true);
  };
  
  const closeModal = () => {
    setShowModal(false);
    setEditingBudget(undefined);
  };
  
  return (
    <SafeAreaView style={style.container}>
      <Header
        title="Orçamentos"
        rightActions={[
          {
            icon: 'add',
            onPress: () => setShowModal(true),
          },
        ]}
      />
      
      {isLoading ? (
        <LoadingState />
      ) : (
        <FlatList
          data={budgets?.results}
          keyExtractor={(item) => item.id}
          renderItem={({ item }) => (
            <BudgetListItem
              budget={item}
              onPress={() => router.push(`/budgets/${item.id}`)}
              onEdit={() => openEditModal(item)}
              showProgress
            />
          )}
          contentContainerStyle={style.listContainer}
          showsVerticalScrollIndicator={false}
        />
      )}
      
      <BudgetModal
        visible={showModal}
        onClose={closeModal}
        budget={editingBudget}
        onSave={editingBudget ? handleEditBudget : handleCreateBudget}
      />
    </SafeAreaView>
  );
};
```

## Profile Screen

### Funcionalidade
Tela de perfil do usuário com informações pessoais e configurações.

### Features
- Informações do usuário (nome, email, foto)
- Configurações de conta
- Preferências da aplicação
- Logout

### Implementação
```typescript
export const Profile = () => {
  const { theme } = useTheme();
  const style = styles(theme);
  
  const { user, logout } = useAuth();
  const { data: userProfile } = useUserProfile();
  
  const [showLogoutModal, setShowLogoutModal] = useState(false);
  
  const handleLogout = async () => {
    await logout();
    setShowLogoutModal(false);
  };
  
  const profileSettings = [
    {
      title: 'Informações Pessoais',
      icon: 'person-outline',
      onPress: () => router.push('/profile/personal-info'),
    },
    {
      title: 'Configurações da Conta',
      icon: 'settings-outline',
      onPress: () => router.push('/profile/account-settings'),
    },
    {
      title: 'Notificações',
      icon: 'notifications-outline',
      onPress: () => router.push('/profile/notifications'),
    },
    {
      title: 'Privacidade e Segurança',
      icon: 'shield-outline',
      onPress: () => router.push('/profile/security'),
    },
  ];
  
  const appSettings = [
    {
      title: 'Tema',
      icon: 'color-palette-outline',
      type: 'navigation' as const,
      onPress: () => router.push('/profile/theme'),
    },
    {
      title: 'Idioma',
      icon: 'language-outline',
      value: 'Português (BR)',
      type: 'value' as const,
      onPress: () => router.push('/profile/language'),
    },
    {
      title: 'Moeda',
      icon: 'logo-bitcoin',
      value: 'BRL (R$)',
      type: 'value' as const,
      onPress: () => router.push('/profile/currency'),
    },
  ];
  
  return (
    <SafeAreaView style={style.container}>
      <Header
        title="Perfil"
        rightActions={[
          {
            icon: 'create-outline',
            onPress: () => router.push('/profile/edit'),
          },
        ]}
      />
      
      <ScrollView style={style.scrollView} showsVerticalScrollIndicator={false}>
        {/* User Info Section */}
        <View style={style.userSection}>
          <TouchableOpacity style={style.avatarContainer}>
            {userProfile?.photo ? (
              <Image source={{ uri: userProfile.photo }} style={style.avatar} />
            ) : (
              <View style={style.avatarPlaceholder}>
                <Ionicons name="person" size={40} color={colors.gray[400]} />
              </View>
            )}
            <View style={style.editAvatarButton}>
              <Ionicons name="camera" size={16} color={colors.white} />
            </View>
          </TouchableOpacity>
          
          <Text variant="h3" style={style.userName}>
            {user?.name || 'Usuário'}
          </Text>
          <Text variant="body" style={style.userEmail}>
            {user?.email}
          </Text>
        </View>
        
        {/* Profile Settings */}
        <View style={style.section}>
          <Text variant="h4" style={style.sectionTitle}>
            Perfil
          </Text>
          {profileSettings.map((item, index) => (
            <SettingsItem
              key={index}
              title={item.title}
              icon={item.icon}
              onPress={item.onPress}
            />
          ))}
        </View>
        
        {/* App Settings */}
        <View style={style.section}>
          <Text variant="h4" style={style.sectionTitle}>
            Aplicativo
          </Text>
          {appSettings.map((item, index) => (
            <SettingsItem
              key={index}
              title={item.title}
              icon={item.icon}
              type={item.type}
              value={item.value}
              onPress={item.onPress}
            />
          ))}
        </View>
        
        {/* Support Section */}
        <View style={style.section}>
          <Text variant="h4" style={style.sectionTitle}>
            Suporte
          </Text>
          <SettingsItem
            title="Central de Ajuda"
            icon="help-circle-outline"
            onPress={() => router.push('/support/faq')}
          />
          <SettingsItem
            title="Fale Conosco"
            icon="mail-outline"
            onPress={() => router.push('/support/contact')}
          />
          <SettingsItem
            title="Sobre o App"
            icon="information-circle-outline"
            onPress={() => router.push('/about')}
          />
        </View>
        
        {/* Logout Section */}
        <View style={style.section}>
          <SettingsItem
            title="Sair da Conta"
            icon="log-out-outline"
            iconColor={colors.danger[500]}
            type="action"
            onPress={() => setShowLogoutModal(true)}
            chevron={false}
          />
        </View>
      </ScrollView>
      
      <ConfirmDeleteModal
        visible={showLogoutModal}
        onClose={() => setShowLogoutModal(false)}
        onConfirm={handleLogout}
        title="Sair da Conta"
        message="Tem certeza que deseja sair da sua conta?"
        confirmText="Sair"
        cancelText="Cancelar"
      />
    </SafeAreaView>
  );
};
```

## AccountsList Screen

### Funcionalidade
Tela de listagem de contas bancárias do usuário.

### Features
- Lista de contas com saldo atual
- Criação de novas contas
- Edição e exclusão de contas
- Visualização de histórico por conta

### Implementação
```typescript
export const AccountsList = () => {
  const { theme } = useTheme();
  const style = styles(theme);
  
  const { data: accounts, isLoading } = useAccounts();
  
  const handleAccountPress = (account: Account) => {
    router.push({
      pathname: '/accounts/[id]',
      params: { id: account.id },
    });
  };
  
  const handleCreateAccount = () => {
    router.push('/accounts/new');
  };
  
  return (
    <SafeAreaView style={style.container}>
      <Header
        title="Contas"
        rightActions={[
          {
            icon: 'add',
            onPress: handleCreateAccount,
          },
        ]}
      />
      
      {isLoading ? (
        <LoadingState />
      ) : (
        <FlatList
          data={accounts?.results}
          keyExtractor={(item) => item.id}
          renderItem={({ item }) => (
            <AccountListItem
              account={item}
              onPress={() => handleAccountPress(item)}
              showBalance
              showLastTransaction
            />
          )}
          contentContainerStyle={style.listContainer}
          ItemSeparatorComponent={() => <View style={style.separator} />}
          showsVerticalScrollIndicator={false}
        />
      )}
      
      <ActionButton
        icon="add"
        position="bottom-right"
        onPress={handleCreateAccount}
      />
    </SafeAreaView>
  );
};
```

## CardsList Screen

### Funcionalidade
Tela de listagem de cartões de crédito do usuário.

### Features
- Lista de cartões com limite e fatura
- Visualização de fatura atual
- Criação de novos cartões
- Gerenciamento de cartões

### Implementação Similar ao AccountsList

## CategoriesList Screen

### Funcionalidade
Tela de listagem e gerenciamento de categorias.

### Features
- Lista hierárquica de categorias
- Criação de categorias e subcategorias
- Edição com seletor de cor e ícone
- Reordenação de categorias

### Implementação
```typescript
export const CategoriesList = () => {
  const { theme } = useTheme();
  const style = styles(theme);
  
  const [showModal, setShowModal] = useState(false);
  const [editingCategory, setEditingCategory] = useState<Category | undefined>();
  
  const { data: categoriesTree } = useCategoriesTree();
  const createCategoryMutation = useCreateCategory();
  const updateCategoryMutation = useUpdateCategory();
  
  const renderCategory = (category: Category, level = 0) => (
    <View key={category.id}>
      <CategoryListItem
        category={category}
        onPress={() => handleCategoryPress(category)}
        onEdit={() => openEditModal(category)}
        level={level}
        showSubcategoriesCount
      />
      {category.subcategories?.map(subcategory => 
        renderCategory(subcategory, level + 1)
      )}
    </View>
  );
  
  const handleCategoryPress = (category: Category) => {
    router.push({
      pathname: '/categories/[id]',
      params: { id: category.id },
    });
  };
  
  const openEditModal = (category?: Category) => {
    setEditingCategory(category);
    setShowModal(true);
  };
  
  return (
    <SafeAreaView style={style.container}>
      <Header
        title="Categorias"
        rightActions={[
          {
            icon: 'add',
            onPress: () => openEditModal(),
          },
        ]}
      />
      
      <ScrollView style={style.scrollView} showsVerticalScrollIndicator={false}>
        {categoriesTree?.map(category => renderCategory(category))}
      </ScrollView>
      
      <CategoryModal
        visible={showModal}
        onClose={() => setShowModal(false)}
        category={editingCategory}
        onSave={editingCategory ? handleEditCategory : handleCreateCategory}
      />
    </SafeAreaView>
  );
};
```

## About Screen

### Funcionalidade
Tela com informações sobre a aplicação.

### Features
- Informações da versão
- Créditos da equipe
- Links para termos e privacidade
- Avaliação na loja

### Implementação
```typescript
export const About = () => {
  const { theme } = useTheme();
  const style = styles(theme);
  
  const appVersion = Constants.expoConfig?.version || '1.0.0';
  const buildNumber = Constants.expoConfig?.extra?.buildNumber || '1';
  
  const aboutItems = [
    {
      title: 'Versão',
      value: `${appVersion} (${buildNumber})`,
      type: 'value' as const,
    },
    {
      title: 'Desenvolvido por',
      value: 'Equipe PoupeAI',
      type: 'value' as const,
    },
    {
      title: 'Termos de Uso',
      icon: 'document-text-outline',
      onPress: () => Linking.openURL('https://poupeai.com/terms'),
    },
    {
      title: 'Política de Privacidade',
      icon: 'shield-outline',
      onPress: () => Linking.openURL('https://poupeai.com/privacy'),
    },
    {
      title: 'Avaliar o App',
      icon: 'star-outline',
      onPress: () => {
        const storeUrl = Platform.select({
          ios: 'https://apps.apple.com/app/poupeai',
          android: 'https://play.google.com/store/apps/details?id=ai.poupe.mobile',
        });
        if (storeUrl) Linking.openURL(storeUrl);
      },
    },
  ];
  
  return (
    <SafeAreaView style={style.container}>
      <Header
        title="Sobre"
        showBackButton
        onBackPress={() => router.back()}
      />
      
      <ScrollView style={style.scrollView} showsVerticalScrollIndicator={false}>
        <View style={style.logoSection}>
          <Image source={require('@/assets/icon.png')} style={style.logo} />
          <Text variant="h2" style={style.appName}>
            PoupeAI
          </Text>
          <Text variant="body" style={style.appDescription}>
            Inteligência artificial para suas finanças pessoais
          </Text>
        </View>
        
        <View style={style.infoSection}>
          {aboutItems.map((item, index) => (
            <SettingsItem
              key={index}
              title={item.title}
              icon={item.icon}
              type={item.type}
              value={item.value}
              onPress={item.onPress}
              chevron={!!item.onPress}
            />
          ))}
        </View>
        
        <View style={style.creditsSection}>
          <Text variant="caption" style={style.creditsText}>
            Feito com ❤️ no Brasil
          </Text>
          <Text variant="caption" style={style.creditsText}>
            © 2025 PoupeAI. Todos os direitos reservados.
          </Text>
        </View>
      </ScrollView>
    </SafeAreaView>
  );
};
```

## Dashboard/Home Screen

### Funcionalidade
Tela principal com resumo financeiro e ações rápidas.

### Features
- Cards de saldo e resumo financeiro
- Transações recentes
- Gráficos de gastos por categoria
- Botões de ação rápida

### Implementação
```typescript
export const Dashboard = () => {
  const { theme } = useTheme();
  const style = styles(theme);
  
  const { data: summary } = useFinancialSummary();
  const { data: recentTransactions } = useRecentTransactions();
  const { data: categoryBreakdown } = useCategoryBreakdown();
  
  return (
    <SafeAreaView style={style.container}>
      <Header
        title="Dashboard"
        showMenuButton
        onMenuPress={() => navigation.openDrawer()}
      />
      
      <ScrollView style={style.scrollView} showsVerticalScrollIndicator={false}>
        {/* Balance Cards */}
        <View style={style.balanceSection}>
          <BalanceCard
            title="Saldo Total"
            balance={summary?.totalBalance || 0}
            change={{
              amount: summary?.balanceChange || 0,
              percentage: summary?.balanceChangePercentage || 0,
              trend: summary?.balanceTrend || 'neutral',
            }}
            period="este mês"
          />
        </View>
        
        {/* Category Breakdown */}
        <CategoriesCard
          categories={categoryBreakdown?.slice(0, 5) || []}
          onViewAll={() => router.push('/reports/categories')}
        />
        
        {/* Estimated Savings */}
        <EstimatedSavingsCard
          currentSavings={summary?.currentSavings || 0}
          estimatedSavings={summary?.estimatedSavings || 0}
          period="este mês"
          onViewDetails={() => router.push('/reports/savings')}
        />
        
        {/* Recent Transactions */}
        <View style={style.section}>
          <View style={style.sectionHeader}>
            <Text variant="h4" style={style.sectionTitle}>
              Transações Recentes
            </Text>
            <TouchableOpacity onPress={() => router.push('/transactions')}>
              <Text variant="body" style={style.seeAllText}>
                Ver todas
              </Text>
            </TouchableOpacity>
          </View>
          
          {recentTransactions?.map(transaction => (
            <TransactionsListItem
              key={transaction.id}
              transaction={transaction}
              onPress={() => router.push(`/transactions/${transaction.id}`)}
              showCategory
            />
          ))}
        </View>
      </ScrollView>
      
      <AddButtonMenu
        position="bottom-right"
        options={[
          {
            id: 'transaction',
            label: 'Nova Transação',
            icon: 'wallet',
            onPress: () => router.push('/transactions/new'),
          },
          {
            id: 'budget',
            label: 'Novo Orçamento',
            icon: 'clipboard',
            onPress: () => router.push('/budgets/new'),
          },
        ]}
      />
    </SafeAreaView>
  );
};
```

## Convenções das Screens

### State Management

```typescript
// State local para UI
const [loading, setLoading] = useState(false);
const [showModal, setShowModal] = useState(false);

// React Query para dados do servidor
const { data, isLoading, error } = useCustomHook();

// Context para estado global
const { user } = useAuth();
const { theme } = useTheme();
```

### Error Handling

```typescript
const handleAction = async () => {
  try {
    setLoading(true);
    await performAction();
    showSuccessToast('Ação realizada com sucesso!');
  } catch (error) {
    showErrorToast(error, 'Erro ao realizar ação');
  } finally {
    setLoading(false);
  }
};
```

### Navigation Patterns

```typescript
// Navegação simples
router.push('/path');

// Navegação com parâmetros
router.push({
  pathname: '/path/[id]',
  params: { id: 'value' },
});

// Navegação com replace
router.replace('/path');

// Voltar
router.back();
```

### Loading States

```typescript
if (isLoading) {
  return <LoadingState />;
}

if (error) {
  return <ErrorState error={error} onRetry={refetch} />;
}

if (!data || data.length === 0) {
  return <EmptyState onAction={handleAction} />;
}
```

---

*Documentação atualizada em: Julho 2025*
