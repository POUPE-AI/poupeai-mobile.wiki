# Integração com API

## Visão Geral

A aplicação PoupeAI Mobile integra com uma API REST para gerenciar dados financeiros. A comunicação é feita através de HTTP requests autenticados com OAuth2, utilizando React Query para cache e sincronização de estados.

## Configuração da API

### Base Configuration

```typescript
// src/config/api.ts
export const API_CONFIG = {
  baseURL: process.env.EXPO_PUBLIC_API_BASE_URL || 'https://api.poupeai.com',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json',
    'Accept': 'application/json',
  },
} as const;

// Endpoints
export const ENDPOINTS = {
  // Auth
  TOKEN_REFRESH: '/auth/refresh',
  USER_PROFILE: '/auth/me',
  
  // Budgets
  BUDGETS: '/budgets',
  BUDGET_DETAIL: (id: string) => `/budgets/${id}`,
  
  // Categories
  CATEGORIES: '/categories',
  CATEGORY_DETAIL: (id: string) => `/categories/${id}`,
  
  // Transactions
  TRANSACTIONS: '/transactions',
  TRANSACTION_DETAIL: (id: string) => `/transactions/${id}`,
  
  // Accounts
  ACCOUNTS: '/accounts',
  ACCOUNT_DETAIL: (id: string) => `/accounts/${id}`,
  
  // Cards
  CARDS: '/cards',
  CARD_DETAIL: (id: string) => `/cards/${id}`,
  
  // Goals
  GOALS: '/goals',
  GOAL_DETAIL: (id: string) => `/goals/${id}`,
} as const;
```

### HTTP Client Setup

```typescript
// src/services/api.ts
import axios, { AxiosInstance, AxiosRequestConfig, AxiosResponse } from 'axios';
import { API_CONFIG } from '@/config/api';
import { getAccessToken, refreshAccessToken, logout } from '@/services/auth';

class ApiClient {
  private client: AxiosInstance;
  
  constructor() {
    this.client = axios.create(API_CONFIG);
    this.setupInterceptors();
  }
  
  private setupInterceptors() {
    // Request interceptor - Add auth token
    this.client.interceptors.request.use(
      async (config) => {
        const token = await getAccessToken();
        if (token) {
          config.headers.Authorization = `Bearer ${token}`;
        }
        return config;
      },
      (error) => Promise.reject(error)
    );
    
    // Response interceptor - Handle token refresh
    this.client.interceptors.response.use(
      (response) => response,
      async (error) => {
        const originalRequest = error.config;
        
        if (error.response?.status === 401 && !originalRequest._retry) {
          originalRequest._retry = true;
          
          try {
            await refreshAccessToken();
            const token = await getAccessToken();
            originalRequest.headers.Authorization = `Bearer ${token}`;
            return this.client(originalRequest);
          } catch (refreshError) {
            await logout();
            return Promise.reject(refreshError);
          }
        }
        
        return Promise.reject(error);
      }
    );
  }
  
  // Generic HTTP methods
  async get<T>(url: string, config?: AxiosRequestConfig): Promise<T> {
    const response = await this.client.get<T>(url, config);
    return response.data;
  }
  
  async post<T>(url: string, data?: any, config?: AxiosRequestConfig): Promise<T> {
    const response = await this.client.post<T>(url, data, config);
    return response.data;
  }
  
  async put<T>(url: string, data?: any, config?: AxiosRequestConfig): Promise<T> {
    const response = await this.client.put<T>(url, data, config);
    return response.data;
  }
  
  async patch<T>(url: string, data?: any, config?: AxiosRequestConfig): Promise<T> {
    const response = await this.client.patch<T>(url, data, config);
    return response.data;
  }
  
  async delete<T>(url: string, config?: AxiosRequestConfig): Promise<T> {
    const response = await this.client.delete<T>(url, config);
    return response.data;
  }
}

export const apiClient = new ApiClient();
```

## Autenticação

### OAuth2 Configuration

```typescript
// src/config/auth.ts
export const AUTH_CONFIG = {
  keycloakServerUrl: process.env.EXPO_PUBLIC_KEYCLOAK_SERVER_URL!,
  realm: process.env.EXPO_PUBLIC_KEYCLOAK_REALM!,
  clientId: process.env.EXPO_PUBLIC_KEYCLOAK_CLIENT_ID!,
  redirectUri: `${process.env.EXPO_PUBLIC_APP_SCHEME}://auth`,
  
  // OAuth2 endpoints
  endpoints: {
    authorization: '/protocol/openid-connect/auth',
    token: '/protocol/openid-connect/token',
    userInfo: '/protocol/openid-connect/userinfo',
    logout: '/protocol/openid-connect/logout',
  },
  
  // Scopes
  scopes: ['openid', 'profile', 'email'],
} as const;
```

### Token Management

```typescript
// src/services/auth.ts
import { SecureStore } from 'expo-secure-store';
import { makeRedirectUri, AuthRequest, ResponseType } from 'expo-auth-session';

interface TokenResponse {
  access_token: string;
  refresh_token: string;
  expires_in: number;
  token_type: string;
}

class AuthService {
  private accessToken: string | null = null;
  private refreshToken: string | null = null;
  private tokenExpiry: number | null = null;
  
  async login() {
    const authRequest = new AuthRequest({
      clientId: AUTH_CONFIG.clientId,
      responseType: ResponseType.Code,
      redirectUri: AUTH_CONFIG.redirectUri,
      scopes: AUTH_CONFIG.scopes,
      usePKCE: true,
      state: this.generateState(),
    });
    
    const result = await authRequest.promptAsync({
      authorizationEndpoint: this.getAuthorizationUrl(),
    });
    
    if (result.type === 'success') {
      const tokens = await this.exchangeCodeForTokens(result.params.code);
      await this.storeTokens(tokens);
      return tokens;
    }
    
    throw new Error('Authentication failed');
  }
  
  async refreshAccessToken(): Promise<string> {
    if (!this.refreshToken) {
      throw new Error('No refresh token available');
    }
    
    const response = await fetch(this.getTokenUrl(), {
      method: 'POST',
      headers: {
        'Content-Type': 'application/x-www-form-urlencoded',
      },
      body: new URLSearchParams({
        grant_type: 'refresh_token',
        refresh_token: this.refreshToken,
        client_id: AUTH_CONFIG.clientId,
      }),
    });
    
    if (!response.ok) {
      throw new Error('Token refresh failed');
    }
    
    const tokens: TokenResponse = await response.json();
    await this.storeTokens(tokens);
    return tokens.access_token;
  }
  
  async getAccessToken(): Promise<string | null> {
    if (this.isTokenValid()) {
      return this.accessToken;
    }
    
    if (this.refreshToken) {
      try {
        return await this.refreshAccessToken();
      } catch (error) {
        await this.logout();
        return null;
      }
    }
    
    return null;
  }
  
  private async storeTokens(tokens: TokenResponse) {
    this.accessToken = tokens.access_token;
    this.refreshToken = tokens.refresh_token;
    this.tokenExpiry = Date.now() + (tokens.expires_in * 1000);
    
    await SecureStore.setItemAsync('accessToken', tokens.access_token);
    await SecureStore.setItemAsync('refreshToken', tokens.refresh_token);
    await SecureStore.setItemAsync('tokenExpiry', this.tokenExpiry.toString());
  }
  
  private isTokenValid(): boolean {
    return this.accessToken && this.tokenExpiry && Date.now() < this.tokenExpiry;
  }
  
  async logout() {
    this.accessToken = null;
    this.refreshToken = null;
    this.tokenExpiry = null;
    
    await SecureStore.deleteItemAsync('accessToken');
    await SecureStore.deleteItemAsync('refreshToken');
    await SecureStore.deleteItemAsync('tokenExpiry');
  }
}

export const authService = new AuthService();
```

## Services Layer

### Base Service

```typescript
// src/services/BaseService.ts
export interface PaginatedResponse<T> {
  results: T[];
  count: number;
  next: string | null;
  previous: string | null;
}

export interface ListFilters {
  limit?: number;
  offset?: number;
  search?: string;
  ordering?: string;
}

export abstract class BaseService<T, CreateData = Partial<T>, UpdateData = Partial<T>> {
  protected abstract baseEndpoint: string;
  
  async list(filters: ListFilters = {}): Promise<PaginatedResponse<T>> {
    const params = new URLSearchParams();
    
    Object.entries(filters).forEach(([key, value]) => {
      if (value !== undefined && value !== null) {
        params.append(key, value.toString());
      }
    });
    
    const queryString = params.toString();
    const endpoint = queryString ? `${this.baseEndpoint}?${queryString}` : this.baseEndpoint;
    
    return apiClient.get<PaginatedResponse<T>>(endpoint);
  }
  
  async get(id: string): Promise<T> {
    return apiClient.get<T>(`${this.baseEndpoint}/${id}`);
  }
  
  async create(data: CreateData): Promise<T> {
    return apiClient.post<T>(this.baseEndpoint, data);
  }
  
  async update(id: string, data: UpdateData): Promise<T> {
    return apiClient.patch<T>(`${this.baseEndpoint}/${id}`, data);
  }
  
  async delete(id: string): Promise<void> {
    return apiClient.delete(`${this.baseEndpoint}/${id}`);
  }
}
```

### Budgets Service

```typescript
// src/services/budgets.ts
import { BaseService, ListFilters } from './BaseService';
import { Budget, BudgetCreateData, BudgetUpdateData } from '@/types/budgets';

export interface BudgetsFilters extends ListFilters {
  category?: string;
  status?: 'active' | 'inactive';
  date_after?: string;
  date_before?: string;
}

class BudgetsService extends BaseService<Budget, BudgetCreateData, BudgetUpdateData> {
  protected baseEndpoint = '/budgets';
  
  async getBudgets(filters: BudgetsFilters = {}) {
    return this.list(filters);
  }
  
  async getBudget(id: string) {
    return this.get(id);
  }
  
  async createBudget(data: BudgetCreateData) {
    return this.create(data);
  }
  
  async updateBudget(id: string, data: BudgetUpdateData) {
    return this.update(id, data);
  }
  
  async deleteBudget(id: string) {
    return this.delete(id);
  }
  
  // Custom endpoints
  async getBudgetStats(id: string): Promise<BudgetStats> {
    return apiClient.get<BudgetStats>(`${this.baseEndpoint}/${id}/stats`);
  }
  
  async duplicateBudget(id: string, data: { name: string }): Promise<Budget> {
    return apiClient.post<Budget>(`${this.baseEndpoint}/${id}/duplicate`, data);
  }
}

export const budgetsService = new BudgetsService();
```

### Categories Service

```typescript
// src/services/categories.ts
import { BaseService, ListFilters } from './BaseService';
import { Category, CategoryCreateData, CategoryUpdateData } from '@/types/categories';

export interface CategoriesFilters extends ListFilters {
  parent?: string;
  type?: 'income' | 'expense';
}

class CategoriesService extends BaseService<Category, CategoryCreateData, CategoryUpdateData> {
  protected baseEndpoint = '/categories';
  
  async getCategories(filters: CategoriesFilters = {}) {
    return this.list(filters);
  }
  
  async getCategory(id: string) {
    return this.get(id);
  }
  
  async createCategory(data: CategoryCreateData) {
    return this.create(data);
  }
  
  async updateCategory(id: string, data: CategoryUpdateData) {
    return this.update(id, data);
  }
  
  async deleteCategory(id: string) {
    return this.delete(id);
  }
  
  // Tree structure methods
  async getCategoryTree(): Promise<CategoryTree[]> {
    return apiClient.get<CategoryTree[]>(`${this.baseEndpoint}/tree`);
  }
  
  async moveCategory(id: string, parentId: string | null): Promise<Category> {
    return apiClient.patch<Category>(`${this.baseEndpoint}/${id}/move`, {
      parent: parentId,
    });
  }
}

export const categoriesService = new CategoriesService();
```

### Transactions Service

```typescript
// src/services/transactions.ts
import { BaseService, ListFilters } from './BaseService';
import { Transaction, TransactionCreateData, TransactionUpdateData } from '@/types/transactions';

export interface TransactionsFilters extends ListFilters {
  category?: string;
  account?: string;
  type?: 'income' | 'expense';
  date_after?: string;
  date_before?: string;
  amount_min?: number;
  amount_max?: number;
}

class TransactionsService extends BaseService<Transaction, TransactionCreateData, TransactionUpdateData> {
  protected baseEndpoint = '/transactions';
  
  async getTransactions(filters: TransactionsFilters = {}) {
    return this.list(filters);
  }
  
  async getTransaction(id: string) {
    return this.get(id);
  }
  
  async createTransaction(data: TransactionCreateData) {
    return this.create(data);
  }
  
  async updateTransaction(id: string, data: TransactionUpdateData) {
    return this.update(id, data);
  }
  
  async deleteTransaction(id: string) {
    return this.delete(id);
  }
  
  // Analytics endpoints
  async getTransactionsSummary(filters: { 
    date_after: string; 
    date_before: string;
    category?: string;
  }): Promise<TransactionsSummary> {
    const params = new URLSearchParams(filters);
    return apiClient.get<TransactionsSummary>(`${this.baseEndpoint}/summary?${params}`);
  }
  
  async getMonthlyReport(year: number, month: number): Promise<MonthlyReport> {
    return apiClient.get<MonthlyReport>(`${this.baseEndpoint}/reports/monthly?year=${year}&month=${month}`);
  }
  
  async getCategoryBreakdown(filters: {
    date_after: string;
    date_before: string;
    type?: 'income' | 'expense';
  }): Promise<CategoryBreakdown[]> {
    const params = new URLSearchParams(filters);
    return apiClient.get<CategoryBreakdown[]>(`${this.baseEndpoint}/breakdown/category?${params}`);
  }
}

export const transactionsService = new TransactionsService();
```

## React Query Integration

### Query Keys Factory

```typescript
// src/hooks/queryKeys.ts
export const queryKeys = {
  // Budgets
  budgets: {
    all: ['budgets'] as const,
    lists: () => [...queryKeys.budgets.all, 'list'] as const,
    list: (filters: Record<string, any>) => [...queryKeys.budgets.lists(), { filters }] as const,
    details: () => [...queryKeys.budgets.all, 'detail'] as const,
    detail: (id: string) => [...queryKeys.budgets.details(), id] as const,
    stats: (id: string) => [...queryKeys.budgets.detail(id), 'stats'] as const,
  },
  
  // Categories
  categories: {
    all: ['categories'] as const,
    lists: () => [...queryKeys.categories.all, 'list'] as const,
    list: (filters: Record<string, any>) => [...queryKeys.categories.lists(), { filters }] as const,
    details: () => [...queryKeys.categories.all, 'detail'] as const,
    detail: (id: string) => [...queryKeys.categories.details(), id] as const,
    tree: () => [...queryKeys.categories.all, 'tree'] as const,
  },
  
  // Transactions
  transactions: {
    all: ['transactions'] as const,
    lists: () => [...queryKeys.transactions.all, 'list'] as const,
    list: (filters: Record<string, any>) => [...queryKeys.transactions.lists(), { filters }] as const,
    details: () => [...queryKeys.transactions.all, 'detail'] as const,
    detail: (id: string) => [...queryKeys.transactions.details(), id] as const,
    summary: (filters: Record<string, any>) => [...queryKeys.transactions.all, 'summary', { filters }] as const,
    reports: {
      all: [...queryKeys.transactions.all, 'reports'] as const,
      monthly: (year: number, month: number) => [...queryKeys.transactions.reports.all, 'monthly', { year, month }] as const,
    },
  },
} as const;
```

### Custom Hooks

```typescript
// src/hooks/useBudgets.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { budgetsService, BudgetsFilters } from '@/services/budgets';
import { queryKeys } from './queryKeys';
import { Budget, BudgetCreateData, BudgetUpdateData } from '@/types/budgets';

export const useBudgets = (filters: BudgetsFilters = {}) => {
  return useQuery({
    queryKey: queryKeys.budgets.list(filters),
    queryFn: () => budgetsService.getBudgets(filters),
    staleTime: 5 * 60 * 1000, // 5 minutes
  });
};

export const useBudget = (id: string) => {
  return useQuery({
    queryKey: queryKeys.budgets.detail(id),
    queryFn: () => budgetsService.getBudget(id),
    enabled: !!id,
  });
};

export const useCreateBudget = () => {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: (data: BudgetCreateData) => budgetsService.createBudget(data),
    onSuccess: (newBudget) => {
      // Update cache
      queryClient.setQueryData<PaginatedResponse<Budget>>(
        queryKeys.budgets.lists(),
        (old) => {
          if (!old) return old;
          return {
            ...old,
            results: [newBudget, ...old.results],
            count: old.count + 1,
          };
        }
      );
      
      // Invalidate related queries
      queryClient.invalidateQueries({ queryKey: queryKeys.budgets.lists() });
    },
  });
};

export const useUpdateBudget = () => {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: ({ id, data }: { id: string; data: BudgetUpdateData }) =>
      budgetsService.updateBudget(id, data),
    onSuccess: (updatedBudget, { id }) => {
      // Update specific budget in cache
      queryClient.setQueryData(queryKeys.budgets.detail(id), updatedBudget);
      
      // Update budget in lists
      queryClient.setQueriesData<PaginatedResponse<Budget>>(
        { queryKey: queryKeys.budgets.lists() },
        (old) => {
          if (!old) return old;
          return {
            ...old,
            results: old.results.map(budget =>
              budget.id === id ? updatedBudget : budget
            ),
          };
        }
      );
    },
  });
};

export const useDeleteBudget = () => {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: (id: string) => budgetsService.deleteBudget(id),
    onSuccess: (_, deletedId) => {
      // Remove from cache
      queryClient.removeQueries({ queryKey: queryKeys.budgets.detail(deletedId) });
      
      // Update lists
      queryClient.setQueriesData<PaginatedResponse<Budget>>(
        { queryKey: queryKeys.budgets.lists() },
        (old) => {
          if (!old) return old;
          return {
            ...old,
            results: old.results.filter(budget => budget.id !== deletedId),
            count: old.count - 1,
          };
        }
      );
    },
  });
};
```

### Error Handling

```typescript
// src/utils/errorHandling.ts
import { AxiosError } from 'axios';
import Toast from 'react-native-toast-message';

export interface ApiError {
  status: number;
  message: string;
  code?: string;
  field_errors?: Record<string, string[]>;
}

export const handleApiError = (error: unknown): ApiError => {
  if (error instanceof AxiosError) {
    const status = error.response?.status || 500;
    const data = error.response?.data;
    
    return {
      status,
      message: data?.message || data?.detail || error.message,
      code: data?.code,
      field_errors: data?.field_errors,
    };
  }
  
  if (error instanceof Error) {
    return {
      status: 500,
      message: error.message,
    };
  }
  
  return {
    status: 500,
    message: 'Erro desconhecido',
  };
};

export const showErrorToast = (error: unknown, fallbackMessage = 'Ocorreu um erro') => {
  const apiError = handleApiError(error);
  
  Toast.show({
    type: 'error',
    text1: 'Erro',
    text2: apiError.message || fallbackMessage,
    visibilityTime: 4000,
  });
};

// Query error handler
export const defaultErrorHandler = (error: unknown) => {
  const apiError = handleApiError(error);
  
  // Don't show toast for authentication errors (handled by AuthContext)
  if (apiError.status === 401) {
    return;
  }
  
  showErrorToast(error);
};
```

### Query Configuration

```typescript
// src/providers/ReactQueryProvider.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { defaultErrorHandler } from '@/utils/errorHandling';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000, // 5 minutes
      gcTime: 10 * 60 * 1000, // 10 minutes
      retry: (failureCount, error) => {
        const apiError = handleApiError(error);
        
        // Don't retry on client errors (4xx)
        if (apiError.status >= 400 && apiError.status < 500) {
          return false;
        }
        
        // Retry up to 3 times for server errors
        return failureCount < 3;
      },
      retryDelay: (attemptIndex) => Math.min(1000 * 2 ** attemptIndex, 30000),
      onError: defaultErrorHandler,
    },
    mutations: {
      retry: 1,
      onError: defaultErrorHandler,
    },
  },
});

export const ReactQueryProvider = ({ children }: { children: React.ReactNode }) => {
  return (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  );
};
```

## Offline Support

### Network Status

```typescript
// src/hooks/useNetworkStatus.ts
import { useEffect, useState } from 'react';
import NetInfo from '@react-native-async-storage/async-storage';

export const useNetworkStatus = () => {
  const [isConnected, setIsConnected] = useState(true);
  const [isInternetReachable, setIsInternetReachable] = useState(true);
  
  useEffect(() => {
    const unsubscribe = NetInfo.addEventListener(state => {
      setIsConnected(state.isConnected ?? false);
      setIsInternetReachable(state.isInternetReachable ?? false);
    });
    
    return unsubscribe;
  }, []);
  
  return {
    isConnected,
    isInternetReachable,
    isOnline: isConnected && isInternetReachable,
  };
};
```

### Offline Mutations

```typescript
// src/hooks/useOfflineMutations.ts
import { useMutation, useQueryClient } from '@tanstack/react-query';
import AsyncStorage from '@react-native-async-storage/async-storage';
import { useNetworkStatus } from './useNetworkStatus';

interface OfflineMutation {
  id: string;
  mutationFn: () => Promise<any>;
  onSuccess?: (data: any) => void;
  onError?: (error: any) => void;
  timestamp: number;
}

const OFFLINE_MUTATIONS_KEY = '@poupeai:offline_mutations';

export const useOfflineMutations = () => {
  const queryClient = useQueryClient();
  const { isOnline } = useNetworkStatus();
  
  const saveMutationForLater = async (mutation: Omit<OfflineMutation, 'timestamp'>) => {
    const storedMutations = await getOfflineMutations();
    const newMutation: OfflineMutation = {
      ...mutation,
      timestamp: Date.now(),
    };
    
    await AsyncStorage.setItem(
      OFFLINE_MUTATIONS_KEY,
      JSON.stringify([...storedMutations, newMutation])
    );
  };
  
  const getOfflineMutations = async (): Promise<OfflineMutation[]> => {
    const stored = await AsyncStorage.getItem(OFFLINE_MUTATIONS_KEY);
    return stored ? JSON.parse(stored) : [];
  };
  
  const executeOfflineMutations = async () => {
    const mutations = await getOfflineMutations();
    
    for (const mutation of mutations) {
      try {
        const result = await mutation.mutationFn();
        mutation.onSuccess?.(result);
      } catch (error) {
        mutation.onError?.(error);
      }
    }
    
    // Clear executed mutations
    await AsyncStorage.removeItem(OFFLINE_MUTATIONS_KEY);
  };
  
  // Execute offline mutations when coming back online
  useEffect(() => {
    if (isOnline) {
      executeOfflineMutations();
    }
  }, [isOnline]);
  
  return {
    saveMutationForLater,
    executeOfflineMutations,
    isOnline,
  };
};
```

## File Upload

### Upload Service

```typescript
// src/services/upload.ts
interface UploadProgress {
  loaded: number;
  total: number;
  percentage: number;
}

class UploadService {
  async uploadFile(
    file: File | { uri: string; type: string; name: string },
    endpoint: string,
    onProgress?: (progress: UploadProgress) => void
  ): Promise<UploadResponse> {
    const formData = new FormData();
    
    if ('uri' in file) {
      // React Native file
      formData.append('file', {
        uri: file.uri,
        type: file.type,
        name: file.name,
      } as any);
    } else {
      // Web file
      formData.append('file', file);
    }
    
    return apiClient.post(endpoint, formData, {
      headers: {
        'Content-Type': 'multipart/form-data',
      },
      onUploadProgress: (progressEvent) => {
        if (onProgress && progressEvent.total) {
          const progress: UploadProgress = {
            loaded: progressEvent.loaded,
            total: progressEvent.total,
            percentage: Math.round((progressEvent.loaded / progressEvent.total) * 100),
          };
          onProgress(progress);
        }
      },
    });
  }
  
  async uploadTransactionReceipt(transactionId: string, file: any): Promise<Receipt> {
    return this.uploadFile(file, `/transactions/${transactionId}/receipt`);
  }
  
  async uploadProfilePhoto(file: any): Promise<ProfilePhoto> {
    return this.uploadFile(file, '/users/profile/photo');
  }
}

export const uploadService = new UploadService();
```

### Upload Hook

```typescript
// src/hooks/useFileUpload.ts
import { useState } from 'react';
import { useMutation } from '@tanstack/react-query';
import { uploadService, UploadProgress } from '@/services/upload';

export const useFileUpload = () => {
  const [progress, setProgress] = useState<UploadProgress | null>(null);
  
  const uploadMutation = useMutation({
    mutationFn: ({ file, endpoint }: { file: any; endpoint: string }) =>
      uploadService.uploadFile(file, endpoint, setProgress),
    onSuccess: () => {
      setProgress(null);
    },
    onError: () => {
      setProgress(null);
    },
  });
  
  return {
    upload: uploadMutation.mutateAsync,
    isUploading: uploadMutation.isPending,
    progress,
    error: uploadMutation.error,
  };
};
```

## API Types

### Response Types

```typescript
// src/types/api.ts
export interface PaginatedResponse<T> {
  results: T[];
  count: number;
  next: string | null;
  previous: string | null;
}

export interface ApiResponse<T> {
  data: T;
  message?: string;
  status: 'success' | 'error';
}

export interface ErrorResponse {
  message: string;
  code?: string;
  field_errors?: Record<string, string[]>;
  timestamp: string;
}

export interface UploadResponse {
  id: string;
  url: string;
  filename: string;
  size: number;
  content_type: string;
  created_at: string;
}
```

### Validation Schemas

```typescript
// src/schemas/validation.ts
import { z } from 'zod';

export const createBudgetSchema = z.object({
  name: z.string().min(1, 'Nome é obrigatório').max(100, 'Nome muito longo'),
  amount: z.number().positive('Valor deve ser positivo'),
  category: z.string().uuid('Categoria inválida'),
  start_date: z.string().regex(/^\d{4}-\d{2}-\d{2}$/, 'Data inválida'),
  end_date: z.string().regex(/^\d{4}-\d{2}-\d{2}$/, 'Data inválida'),
  description: z.string().max(500, 'Descrição muito longa').optional(),
});

export const createTransactionSchema = z.object({
  description: z.string().min(1, 'Descrição é obrigatória'),
  amount: z.number().refine((val) => val !== 0, 'Valor não pode ser zero'),
  category: z.string().uuid('Categoria inválida'),
  account: z.string().uuid('Conta inválida'),
  date: z.string().regex(/^\d{4}-\d{2}-\d{2}$/, 'Data inválida'),
  notes: z.string().max(1000, 'Notas muito longas').optional(),
});

export type CreateBudgetData = z.infer<typeof createBudgetSchema>;
export type CreateTransactionData = z.infer<typeof createTransactionSchema>;
```

---

*Documentação atualizada em: Julho 2025*
