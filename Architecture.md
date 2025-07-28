# Arquitetura

## Visão Geral

O PoupeAI Mobile é uma aplicação React Native construída com Expo, seguindo uma arquitetura modular e escalável. A aplicação utiliza padrões modernos de desenvolvimento mobile e está estruturada para facilitar manutenção e expansão.

## Stack Tecnológico

### Core Technologies

| Tecnologia | Versão | Propósito |
|------------|--------|-----------|
| React Native | 0.76.9 | Framework mobile |
| Expo | 52.0 | Plataforma de desenvolvimento |
| TypeScript | 5.3 | Tipagem estática |
| React | 18.3 | Library UI |

### Navigation & Routing

| Tecnologia | Versão | Propósito |
|------------|--------|-----------|
| Expo Router | 4.0 | Roteamento file-based |
| React Navigation | 6.x | Navegação nativa |

### State Management

| Tecnologia | Versão | Propósito |
|------------|--------|-----------|
| React Query | 5.83 | Server state |
| Context API | Built-in | Client state |
| AsyncStorage | 1.21 | Persistência local |

### Authentication & Security

| Tecnologia | Versão | Propósito |
|------------|--------|-----------|
| OAuth2 PKCE | Standard | Autenticação segura |
| Keycloak | Integration | Identity provider |
| Expo SecureStore | Built-in | Armazenamento seguro |

## Arquitetura de Pastas

```
src/
├── components/          # Componentes UI (Atomic Design)
│   ├── atoms/          # Componentes básicos
│   ├── molecules/      # Combinações de átomos
│   └── screens/        # Telas completas
├── contexts/           # React Contexts
├── hooks/              # Custom hooks
├── services/           # Camada de serviços/API
├── types/              # Definições TypeScript
├── utils/              # Funções utilitárias
├── constants/          # Constantes da aplicação
├── config/             # Configurações
└── providers/          # Providers React
```

### Atomic Design Pattern

A organização dos componentes segue o padrão Atomic Design:

#### Atoms (Componentes Básicos)
- **Button**: Botões reutilizáveis com variantes
- **Text**: Componente de texto tipado
- **FormField**: Input com validação
- **ModalContainer**: Container base para modais

#### Molecules (Combinações)
- **Header**: Cabeçalho com navegação
- **TransactionsList**: Lista de transações
- **BudgetModal**: Modal de criação/edição de orçamento
- **CategoryDropdown**: Seletor de categorias

#### Screens (Telas Completas)
- **Transactions**: Tela de transações
- **BudgetsList**: Lista de orçamentos
- **Profile**: Perfil do usuário

## Padrões de Arquitetura

### Component Pattern

Cada componente segue uma estrutura consistente:

```typescript
// Estrutura de arquivos
ComponentName/
├── index.tsx           # Lógica e JSX
└── styles.ts          # Estilos theme-aware

// Padrão de implementação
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

### Service Layer Pattern

Camada de abstração para comunicação com APIs:

```typescript
// services/base.ts
class BaseService {
  protected async request<T>(
    endpoint: string,
    options: RequestOptions
  ): Promise<T> {
    // Implementação base
  }
}

// services/budgets.ts
class BudgetsService extends BaseService {
  async getBudgets(filters: BudgetFilters): Promise<BudgetsResponse> {
    return this.request('/budgets', { params: filters });
  }
}
```

### Query Keys Pattern

Hierarquia estruturada para React Query:

```typescript
export const budgetsKeys = {
  all: ['budgets'] as const,
  lists: () => [...budgetsKeys.all, 'list'] as const,
  list: (filters: Record<string, any>) => [
    ...budgetsKeys.lists(), 
    { filters }
  ] as const,
  details: () => [...budgetsKeys.all, 'detail'] as const,
  detail: (id: string) => [...budgetsKeys.details(), id] as const,
};
```

## Fluxo de Dados

### Estado da Aplicação

#### Server State (React Query)
- **Budgets**: Orçamentos do usuário
- **Categories**: Categorias de gastos
- **Transactions**: Histórico financeiro
- **User Profile**: Dados do perfil

#### Client State (Context API)
- **Authentication**: Estado de autenticação
- **Theme**: Tema atual (light/dark/system)
- **Navigation**: Estado de navegação

#### Local Storage (AsyncStorage)
- **@poupeai:user**: Dados do usuário
- **@poupeai:tokens**: Tokens de autenticação
- **@poupeai:themeMode**: Preferência de tema

### Fluxo de Autenticação

```mermaid
graph TD
    A[App Start] --> B{Token Valid?}
    B -->|Yes| C[Navigate to App]
    B -->|No| D[Show Login]
    D --> E[OAuth2 PKCE Flow]
    E --> F[Keycloak Authorization]
    F --> G[Exchange Code for Token]
    G --> H[Store Tokens]
    H --> C
    
    C --> I{Token Expired?}
    I -->|Yes| J[Refresh Token]
    I -->|No| K[Continue]
    J --> L{Refresh Success?}
    L -->|Yes| K
    L -->|No| D
```

### Data Flow Pattern

```typescript
// 1. User Action
const handleCreateBudget = (data: BudgetData) => {
  // 2. Service Call
  createBudgetMutation.mutateAsync(data);
};

// 3. Service Layer
const createBudget = async (data: BudgetData) => {
  const response = await budgetsService.create(data);
  return response;
};

// 4. Query Invalidation
const createBudgetMutation = useMutation({
  mutationFn: createBudget,
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: budgetsKeys.lists() });
  },
});

// 5. UI Update (automatic via React Query)
const { data: budgets } = useBudgets();
```

## Sistema de Temas

### Theme Architecture

```typescript
// Theme Types
type ThemeMode = 'light' | 'dark' | 'system';
type ThemeType = 'light' | 'dark';

// Theme Context
interface ThemeContextType {
  themeMode: ThemeMode;
  theme: ThemeType;
  setThemeMode: (mode: ThemeMode) => void;
}

// Theme Provider
export const ThemeProvider = ({ children }: Props) => {
  const [themeMode, setThemeMode] = useState<ThemeMode>('system');
  const theme = useSystemTheme(themeMode);
  
  return (
    <ThemeContext.Provider value={{ themeMode, theme, setThemeMode }}>
      {children}
    </ThemeContext.Provider>
  );
};
```

### Theme-Aware Styling

```typescript
// constants/theme.ts
export const colors = {
  primary: {
    50: '#FFF7ED',
    500: '#FF660F',
    900: '#9A3412',
  },
  theme: {
    light: {
      background: '#FFFFFF',
      surface: '#F8FAFC',
      text: '#1E293B',
      border: '#E2E8F0',
    },
    dark: {
      background: '#0F172A',
      surface: '#1E293B',
      text: '#F1F5F9',
      border: '#334155',
    },
  },
};

// Component styles
export const styles = (theme: ThemeType) => StyleSheet.create({
  container: {
    backgroundColor: colors.theme[theme].background,
    borderColor: colors.theme[theme].border,
  },
});
```

## Navegação

### File-based Routing

```
app/
├── _layout.tsx         # Root layout (providers)
├── login.tsx          # Login screen
└── (drawer)/          # Authenticated section
    ├── _layout.tsx    # Drawer navigation
    └── (tabs)/        # Tab navigation
        ├── _layout.tsx    # Tab bar
        ├── index.tsx      # Home/Dashboard
        ├── transactions.tsx
        ├── budgets.tsx
        └── profile.tsx
```

### Navigation Patterns

#### Deep Linking
```typescript
// app.json
{
  "expo": {
    "scheme": "ai.poupe",
    "web": {
      "bundler": "metro"
    }
  }
}

// Supported URLs
ai.poupe://transactions
ai.poupe://budgets/123
ai.poupe://profile/settings
```

#### Programmatic Navigation
```typescript
import { router } from 'expo-router';

// Navigation actions
router.push('/transactions');
router.replace('/login');
router.back();

// With parameters
router.push({
  pathname: '/budgets/[id]',
  params: { id: '123' }
});
```

## Performance Optimizations

### React Query Optimizations

```typescript
// Prefetching
const prefetchBudgets = () => {
  queryClient.prefetchQuery({
    queryKey: budgetsKeys.lists(),
    queryFn: () => budgetsService.getBudgets(),
    staleTime: 5 * 60 * 1000, // 5 minutes
  });
};

// Background refetching
const { data } = useBudgets({
  refetchOnWindowFocus: false,
  refetchOnMount: false,
  staleTime: 5 * 60 * 1000,
});

// Optimistic updates
const updateBudgetMutation = useMutation({
  mutationFn: updateBudget,
  onMutate: async (newBudget) => {
    await queryClient.cancelQueries({ queryKey: budgetsKeys.lists() });
    
    const previousBudgets = queryClient.getQueryData(budgetsKeys.lists());
    
    queryClient.setQueryData(budgetsKeys.lists(), (old) => ({
      ...old,
      results: old.results.map(budget =>
        budget.id === newBudget.id ? { ...budget, ...newBudget } : budget
      ),
    }));
    
    return { previousBudgets };
  },
  onError: (err, newBudget, context) => {
    queryClient.setQueryData(budgetsKeys.lists(), context.previousBudgets);
  },
  onSettled: () => {
    queryClient.invalidateQueries({ queryKey: budgetsKeys.lists() });
  },
});
```

### Component Optimizations

```typescript
// Memoization
const TransactionItem = React.memo(({ transaction, onPress }: Props) => {
  const handlePress = useCallback(() => {
    onPress(transaction.id);
  }, [transaction.id, onPress]);
  
  return (
    <TouchableOpacity onPress={handlePress}>
      {/* Component content */}
    </TouchableOpacity>
  );
});

// Virtual Lists for large datasets
import { FlashList } from '@shopify/flash-list';

const TransactionsList = ({ transactions }: Props) => {
  const renderItem = useCallback(({ item }: { item: Transaction }) => (
    <TransactionItem transaction={item} onPress={handlePress} />
  ), [handlePress]);
  
  return (
    <FlashList
      data={transactions}
      renderItem={renderItem}
      estimatedItemSize={80}
      keyExtractor={(item) => item.id}
    />
  );
};
```

### Bundle Optimization

```javascript
// metro.config.js
const { getDefaultConfig } = require('expo/metro-config');

const config = getDefaultConfig(__dirname);

// Tree shaking
config.resolver.unstable_enableSymlinks = true;

// Asset optimization
config.transformer.assetPlugins = ['expo-asset/tools/hashAssetFiles'];

module.exports = config;
```

## Security

### Authentication Security

```typescript
// OAuth2 with PKCE
const authConfig = {
  clientId: process.env.EXPO_PUBLIC_KEYCLOAK_CLIENT_ID,
  redirectUri: `${process.env.EXPO_PUBLIC_APP_SCHEME}://auth`,
  responseType: ResponseType.Code,
  scopes: ['openid', 'profile', 'email'],
  usePKCE: true, // Proof Key for Code Exchange
  useNonce: true,
};

// Secure token storage
const storeTokens = async (tokens: TokenResponse) => {
  await SecureStore.setItemAsync('accessToken', tokens.accessToken);
  await SecureStore.setItemAsync('refreshToken', tokens.refreshToken);
};
```

### API Security

```typescript
// Request interceptors
api.interceptors.request.use(async (config) => {
  const token = await getAccessToken();
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Response interceptors
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      const refreshed = await refreshAccessToken();
      if (refreshed) {
        return api.request(error.config);
      }
      await logout();
    }
    return Promise.reject(error);
  }
);
```

### Data Validation

```typescript
// Input validation with Zod
import { z } from 'zod';

const budgetSchema = z.object({
  name: z.string().min(1, 'Nome é obrigatório'),
  amount: z.number().positive('Valor deve ser positivo'),
  category: z.string().uuid('Categoria inválida'),
  startDate: z.string().regex(/^\d{4}-\d{2}-\d{2}$/, 'Data inválida'),
});

type BudgetFormData = z.infer<typeof budgetSchema>;

const validateBudget = (data: unknown): BudgetFormData => {
  return budgetSchema.parse(data);
};
```

## Error Handling

### Global Error Boundary

```typescript
// ErrorBoundary.tsx
class ErrorBoundary extends React.Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false };
  }
  
  static getDerivedStateFromError(error: Error): State {
    return { hasError: true };
  }
  
  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    // Log error to crash reporting service
    console.error('ErrorBoundary caught an error:', error, errorInfo);
  }
  
  render() {
    if (this.state.hasError) {
      return <ErrorFallback onRetry={this.handleRetry} />;
    }
    
    return this.props.children;
  }
}
```

### API Error Handling

```typescript
// Error types
interface ApiError {
  status: number;
  message: string;
  code?: string;
}

// Error handling utility
export const handleApiError = (error: unknown): ApiError => {
  if (error instanceof AxiosError) {
    return {
      status: error.response?.status || 500,
      message: error.response?.data?.message || error.message,
      code: error.response?.data?.code,
    };
  }
  
  return {
    status: 500,
    message: 'Erro interno do servidor',
  };
};

// Query error handling
const { data, error } = useBudgets({
  retry: (failureCount, error) => {
    const apiError = handleApiError(error);
    return apiError.status >= 500 && failureCount < 3;
  },
  onError: (error) => {
    const apiError = handleApiError(error);
    Toast.show({
      type: 'error',
      text1: 'Erro',
      text2: apiError.message,
    });
  },
});
```

## Testing Architecture

### Testing Strategy

```
__tests__/
├── unit/                # Testes unitários
│   ├── components/      # Componentes isolados
│   ├── hooks/          # Custom hooks
│   └── utils/          # Funções utilitárias
├── integration/        # Testes de integração
│   ├── api/           # Testes de API
│   └── flows/         # Fluxos completos
└── e2e/               # Testes end-to-end
    └── scenarios/     # Cenários de usuário
```

### Test Patterns

```typescript
// Component testing
const renderWithProviders = (component: React.ReactElement) => {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  });
  
  return render(
    <QueryClientProvider client={queryClient}>
      <ThemeProvider>
        {component}
      </ThemeProvider>
    </QueryClientProvider>
  );
};

// Hook testing
const { result } = renderHook(() => useBudgets(), {
  wrapper: ({ children }) => (
    <QueryClientProvider client={testQueryClient}>
      {children}
    </QueryClientProvider>
  ),
});
```

## Monitoring & Analytics

### Performance Monitoring

```typescript
// Performance tracking
export const trackPerformance = (name: string, fn: () => Promise<any>) => {
  return async (...args: any[]) => {
    const start = performance.now();
    try {
      const result = await fn.apply(this, args);
      const duration = performance.now() - start;
      
      // Log to analytics
      analytics.track('performance', {
        operation: name,
        duration,
        success: true,
      });
      
      return result;
    } catch (error) {
      const duration = performance.now() - start;
      
      analytics.track('performance', {
        operation: name,
        duration,
        success: false,
        error: error.message,
      });
      
      throw error;
    }
  };
};
```

### User Analytics

```typescript
// User behavior tracking
export const trackUserAction = (action: string, properties?: object) => {
  analytics.track(action, {
    timestamp: new Date().toISOString(),
    screen: getCurrentRoute(),
    ...properties,
  });
};

// Usage in components
const handleCreateBudget = (data: BudgetData) => {
  trackUserAction('budget_created', {
    category: data.category,
    amount: data.amount,
  });
  
  createBudgetMutation.mutateAsync(data);
};
```

---

*Documentação atualizada em: Julho 2025*
