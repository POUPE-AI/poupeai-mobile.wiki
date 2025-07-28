# Sistema de Design

## Visão Geral

O PoupeAI Mobile utiliza um sistema de design consistente e escalável, baseado em princípios de design centrado no usuário e acessibilidade. O sistema garante consistência visual e funcional em toda a aplicação.

## Paleta de Cores

### Cores Primárias

```typescript
export const colors = {
  // Primary Brand Colors
  primary: {
    100: '#ffe0cc',  // Mais claro
    200: '#ffb88f',
    300: '#ff944d',
    400: '#ff7a26',
    500: '#ff660f',  // Cor principal da marca
    600: '#e65c0d',
    700: '#cc520c',
    800: '#b3470a',
    900: '#993d08',  // Mais escuro
  },
  
  // Feedback Colors (Cores Semânticas)
  feedback: {
    success: '#28a745',  // Verde para sucesso
    warning: '#ffc107',  // Amarelo para avisos
    error: '#dc3545',    // Vermelho para erros
    info: '#17a2b8',     // Azul para informações
  },
  
  // Theme Colors (Cores por Tema)
  theme: {
    light: {
      background: '#ffffff',    // Fundo principal claro
      surface: '#f8f8f8',      // Superfície clara
      surfaceAlt: '#f0f0f0',   // Superfície alternativa
      text: '#1a1a1a',         // Texto principal escuro
      textSecondary: '#555555', // Texto secundário
      border: '#e0e0e0'        // Bordas claras
    },
    dark: {
      background: '#121212',    // Fundo principal escuro
      surface: '#1e1e1e',      // Superfície escura
      surfaceAlt: '#2c2c2c',   // Superfície alternativa
      text: '#e5e5e5',         // Texto principal claro
      textSecondary: '#aaaaaa', // Texto secundário
      border: '#333333'        // Bordas escuras
    }
  }
};
```

### Como Usar as Cores

```typescript
import { colors } from '@/constants/theme';

// Cores primárias da marca
const primaryButton = {
  backgroundColor: colors.primary[500], // Cor principal
  borderColor: colors.primary[600],     // Borda mais escura
};

// Cores de feedback
const successMessage = {
  backgroundColor: colors.feedback.success,
  color: '#ffffff',
};

// Cores por tema (via contexto)
const { theme } = useTheme();
const containerStyle = {
  backgroundColor: colors.theme[theme].background,
  borderColor: colors.theme[theme].border,
};
```

## Tipografia

### Sistema de Fontes

O projeto utiliza as fontes padrão do sistema para cada plataforma:

```typescript
// Fontes do sistema (React Native padrão)
const systemFonts = {
  ios: 'System',
  android: 'Roboto',
  default: 'System',
};

// Pesos de fonte disponíveis
const fontWeights = {
  normal: '400',
  medium: '500',
  semibold: '600',
  bold: '700',
};
```

### Escala Tipográfica Recomendada

Para manter consistência, recomenda-se seguir esta escala tipográfica:

```typescript
export const typography = {
  // Títulos grandes
  h1: {
    fontSize: 28,
    lineHeight: 36,
    fontWeight: '700',
  },
  
  h2: {
    fontSize: 24,
    lineHeight: 32,
    fontWeight: '600',
  },
  
  h3: {
    fontSize: 20,
    lineHeight: 28,
    fontWeight: '600',
  },
  
  h4: {
    fontSize: 18,
    lineHeight: 24,
    fontWeight: '500',
  },
  
  // Texto do corpo
  body: {
    fontSize: 16,
    lineHeight: 24,
    fontWeight: '400',
  },
  
  bodySmall: {
    fontSize: 14,
    lineHeight: 20,
    fontWeight: '400',
  },
  
  // Texto secundário
  caption: {
    fontSize: 12,
    lineHeight: 16,
    fontWeight: '400',
  },
  
  // Labels
  label: {
    fontSize: 14,
    lineHeight: 20,
    fontWeight: '500',
  },
};
```

### Implementação nos Componentes

```typescript
// Exemplo de uso em estilos
const styles = (theme: ThemeType) => StyleSheet.create({
  title: {
    fontSize: 24,
    lineHeight: 32,
    fontWeight: '600',
    color: colors.theme[theme].text,
  },
  
  body: {
    fontSize: 16,
    lineHeight: 24,
    fontWeight: '400',
    color: colors.theme[theme].textSecondary,
  },
  
  caption: {
    fontSize: 12,
    lineHeight: 16,
    fontWeight: '400',
    color: colors.theme[theme].textSecondary,
  },
});
```

## Espaçamento

### Sistema de Espaçamento

Sistema de espaçamento baseado em múltiplos de 4px para consistência:

```typescript
export const spacing = {
  xs: 4,     // 4px - Espaçamento mínimo
  sm: 8,     // 8px - Espaçamento pequeno
  md: 12,    // 12px - Espaçamento médio
  lg: 16,    // 16px - Espaçamento padrão
  xl: 20,    // 20px - Espaçamento grande
  xxl: 24,   // 24px - Espaçamento extra grande
  xxxl: 32,  // 32px - Espaçamento máximo
};
```

### Padrões de Layout

```typescript
// Padrões recomendados para uso consistente
export const layoutSpacing = {
  // Padding de containers
  screenPadding: 16,        // Padding das telas
  containerPadding: 12,     // Padding de containers
  
  // Margens entre elementos
  componentMargin: 16,      // Margem entre componentes
  sectionMargin: 24,        // Margem entre seções
  
  // Espaçamento interno
  buttonPadding: 12,        // Padding interno de botões
  inputPadding: 8,          // Padding interno de inputs
  cardPadding: 16,          // Padding interno de cards
};
```

### Exemplo de Uso

```typescript
const styles = (theme: ThemeType) => StyleSheet.create({
  container: {
    flex: 1,
    padding: 16,                    // layoutSpacing.screenPadding
    backgroundColor: colors.theme[theme].background,
  },
  
  card: {
    padding: 16,                    // layoutSpacing.cardPadding
    marginBottom: 16,               // layoutSpacing.componentMargin
    backgroundColor: colors.theme[theme].surface,
    borderRadius: 8,
  },
  
  button: {
    paddingHorizontal: 16,
    paddingVertical: 12,            // layoutSpacing.buttonPadding
    marginTop: 8,
  },
});
```

## Componentes Base

### Elevação e Sombras

Sistema de sombras para dar profundidade aos componentes:

```typescript
export const shadows = {
  // Sem sombra
  none: {
    shadowOffset: { width: 0, height: 0 },
    shadowOpacity: 0,
    shadowRadius: 0,
    elevation: 0,
  },
  
  // Sombra leve - para cards e botões
  light: {
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 2,
  },
  
  // Sombra média - para modais e dropdowns
  medium: {
    shadowOffset: { width: 0, height: 4 },
    shadowOpacity: 0.15,
    shadowRadius: 8,
    elevation: 4,
  },
  
  // Sombra forte - para elementos flutuantes
  strong: {
    shadowOffset: { width: 0, height: 8 },
    shadowOpacity: 0.2,
    shadowRadius: 16,
    elevation: 8,
  },
};
```

### Border Radius

```typescript
export const borderRadius = {
  none: 0,
  small: 4,    // Para inputs e elementos pequenos
  medium: 8,   // Para cards e botões (padrão)
  large: 12,   // Para modais e containers grandes
  round: 50,   // Para avatares e elementos circulares
};
```

### Exemplo de Uso dos Componentes Base

```typescript
const styles = (theme: ThemeType) => StyleSheet.create({
  // Card com sombra leve
  card: {
    backgroundColor: colors.theme[theme].surface,
    borderRadius: 8,                    // borderRadius.medium
    ...shadows.light,
    padding: 16,
  },
  
  // Botão principal
  primaryButton: {
    backgroundColor: colors.primary[500],
    borderRadius: 8,                    // borderRadius.medium
    ...shadows.light,
    paddingHorizontal: 16,
    paddingVertical: 12,
  },
  
  // Modal
  modal: {
    backgroundColor: colors.theme[theme].background,
    borderRadius: 12,                   // borderRadius.large
    ...shadows.strong,
    padding: 24,
  },
  
  // Avatar circular
  avatar: {
    width: 40,
    height: 40,
    borderRadius: 20,                   // borderRadius.round
    backgroundColor: colors.theme[theme].surface,
  },
});
```

## Iconografia

### Conjunto de Ícones

Utilizamos a biblioteca `@expo/vector-icons` com o conjunto Ionicons:

```typescript
export const iconSizes = {
  xs: 12,
  sm: 16,
  md: 20,
  lg: 24,
  xl: 32,
  '2xl': 40,
  '3xl': 48,
};

// Ícones comuns da aplicação
export const commonIcons = {
  // Navegação
  home: 'home-outline',
  back: 'arrow-back',
  menu: 'menu',
  close: 'close',
  
  // Ações
  add: 'add',
  edit: 'create-outline',
  delete: 'trash-outline',
  save: 'checkmark',
  search: 'search',
  filter: 'filter',
  
  // Financeiro
  wallet: 'wallet-outline',
  card: 'card-outline',
  bank: 'business-outline',
  money: 'cash-outline',
  budget: 'clipboard-outline',
  goal: 'flag-outline',
  
  // Categorias
  food: 'restaurant-outline',
  transport: 'car-outline',
  shopping: 'bag-outline',
  health: 'medical-outline',
  education: 'school-outline',
  entertainment: 'game-controller-outline',
  
  // Estados
  success: 'checkmark-circle',
  warning: 'warning',
  error: 'alert-circle',
  info: 'information-circle',
  
  // Usuário
  person: 'person-outline',
  settings: 'settings-outline',
  logout: 'log-out-outline',
  
  // Interface
  chevronRight: 'chevron-forward',
  chevronDown: 'chevron-down',
  eye: 'eye-outline',
  eyeOff: 'eye-off-outline',
};
```

## Animações

### Configurações de Animação

```typescript
export const animations = {
  // Durations
  duration: {
    fast: 150,
    normal: 300,
    slow: 500,
  },
  
  // Easing functions
  easing: {
    linear: 'linear',
    easeIn: 'ease-in',
    easeOut: 'ease-out',
    easeInOut: 'ease-in-out',
  },
  
  // Spring configurations
  spring: {
    gentle: {
      damping: 10,
      stiffness: 100,
    },
    wobbly: {
      damping: 8,
      stiffness: 100,
    },
    stiff: {
      damping: 15,
      stiffness: 200,
    },
  },
};
```

### Animações Predefinidas

```typescript
import { Animated } from 'react-native';

export const createFadeAnimation = (
  value: Animated.Value,
  toValue: number,
  duration = animations.duration.normal
) => {
  return Animated.timing(value, {
    toValue,
    duration,
    useNativeDriver: true,
  });
};

export const createScaleAnimation = (
  value: Animated.Value,
  toValue: number,
  duration = animations.duration.fast
) => {
  return Animated.timing(value, {
    toValue,
    duration,
    useNativeDriver: true,
  });
};

export const createSlideAnimation = (
  value: Animated.Value,
  toValue: number,
  duration = animations.duration.normal
) => {
  return Animated.timing(value, {
    toValue,
    duration,
    useNativeDriver: true,
  });
};
```

## Responsividade

### Breakpoints

```typescript
import { Dimensions } from 'react-native';

const { width, height } = Dimensions.get('window');

export const breakpoints = {
  xs: 0,
  sm: 576,
  md: 768,
  lg: 992,
  xl: 1200,
};

export const device = {
  isSmall: width < breakpoints.sm,
  isMedium: width >= breakpoints.sm && width < breakpoints.md,
  isLarge: width >= breakpoints.md,
  
  isShort: height < 700,
  isTall: height >= 900,
};
```

### Utility Functions

```typescript
export const responsive = {
  // Scaled values based on screen width
  scale: (size: number) => {
    const baseWidth = 375; // iPhone 6/7/8 width
    return (width / baseWidth) * size;
  },
  
  // Vertical scale based on screen height
  verticalScale: (size: number) => {
    const baseHeight = 667; // iPhone 6/7/8 height
    return (height / baseHeight) * size;
  },
  
  // Moderate scale - less aggressive scaling
  moderateScale: (size: number, factor = 0.5) => {
    return size + (responsive.scale(size) - size) * factor;
  },
  
  // Font size scaling
  fontSize: (size: number) => {
    return responsive.moderateScale(size, 0.3);
  },
};
```

## Sistema de Temas

### Theme Provider

O sistema de temas do PoupeAI utiliza React Context para gerenciar o estado global do tema:

```typescript
// Tipo do tema
export type ThemeType = 'light' | 'dark';

// Context do tema
interface ThemeContextType {
  theme: ThemeType;
  setTheme: (theme: ThemeType) => void;
  toggleTheme: () => void;
}

// Hook para usar o tema
export const useTheme = () => {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within a ThemeProvider');
  }
  return context;
};
```

### Pattern de Estilos Theme-Aware

Todos os componentes seguem este padrão para suportar temas:

```typescript
// Padrão para estilos que mudam com o tema
export const styles = (theme: ThemeType) => StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: colors.theme[theme].background,
  },
  
  surface: {
    backgroundColor: colors.theme[theme].surface,
    borderColor: colors.theme[theme].border,
    borderWidth: 1,
    borderRadius: 8,
  },
  
  text: {
    color: colors.theme[theme].text,
    fontSize: 16,
    lineHeight: 24,
  },
  
  textSecondary: {
    color: colors.theme[theme].textSecondary,
    fontSize: 14,
    lineHeight: 20,
  },
});

// Uso no componente
export const MyComponent = () => {
  const { theme } = useTheme();
  const style = styles(theme);
  
  return (
    <View style={style.container}>
      <Text style={style.text}>Título</Text>
      <Text style={style.textSecondary}>Subtítulo</Text>
    </View>
  );
};
```

### Exemplo de Implementação do ThemeProvider

```typescript
// src/contexts/ThemeContext.tsx
export const ThemeProvider = ({ children }: { children: React.ReactNode }) => {
  const [theme, setTheme] = useState<ThemeType>('light');
  
  const toggleTheme = () => {
    setTheme(prev => prev === 'light' ? 'dark' : 'light');
  };
  
  return (
    <ThemeContext.Provider value={{ theme, setTheme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
};
```

## Acessibilidade

### Configurações de Acessibilidade

```typescript
export const accessibility = {
  // Minimum touch target size
  minimumTouchTarget: 44,
  
  // Color contrast ratios
  contrastRatios: {
    normal: 4.5,
    large: 3.0,
  },
  
  // Focus styles
  focus: {
    borderWidth: 2,
    borderColor: colors.primary[500],
    borderRadius: borderRadius.md,
  },
  
  // Screen reader labels
  labels: {
    button: 'Botão',
    link: 'Link',
    image: 'Imagem',
    input: 'Campo de entrada',
    loading: 'Carregando',
    error: 'Erro',
  },
};
```

### Helpers de Acessibilidade

```typescript
export const a11y = {
  // Create accessible button props
  button: (label: string, hint?: string) => ({
    accessible: true,
    accessibilityRole: 'button' as const,
    accessibilityLabel: label,
    accessibilityHint: hint,
  }),
  
  // Create accessible input props
  input: (label: string, value?: string) => ({
    accessible: true,
    accessibilityRole: 'text' as const,
    accessibilityLabel: label,
    accessibilityValue: value ? { text: value } : undefined,
  }),
  
  // Create accessible heading props
  heading: (level: 1 | 2 | 3 | 4 | 5 | 6) => ({
    accessible: true,
    accessibilityRole: 'header' as const,
    accessibilityLevel: level,
  }),
  
  // Create loading state props
  loading: (description?: string) => ({
    accessible: true,
    accessibilityRole: 'progressbar' as const,
    accessibilityLabel: description || 'Carregando conteúdo',
  }),
};
```

## Guias de Uso

### Cores

```typescript
import { colors } from '@/constants/theme';

// ✅ Bom: Usar o sistema de cores do projeto
const buttonStyle = {
  backgroundColor: colors.primary[500],    // Cor principal da marca
  borderColor: colors.primary[600],        // Borda mais escura
};

// ✅ Bom: Usar cores de feedback
const errorStyle = {
  backgroundColor: colors.feedback.error,
  color: '#ffffff',
};

// ✅ Bom: Usar cores por tema
const { theme } = useTheme();
const containerStyle = {
  backgroundColor: colors.theme[theme].background,
  borderColor: colors.theme[theme].border,
};

// ❌ Evitar: Cores hardcoded
const badButtonStyle = {
  backgroundColor: '#ff660f',  // Use colors.primary[500]
  color: '#ffffff',
};
```

### Tipografia

```typescript
// ✅ Bom: Usar tamanhos consistentes
const textStyle = {
  fontSize: 16,        // Tamanho do body
  lineHeight: 24,      // Line height proporcional
  fontWeight: '400',   // Peso normal
  color: colors.theme[theme].text,
};

// ✅ Bom: Títulos com hierarquia
const titleStyle = {
  fontSize: 24,        // h2
  lineHeight: 32,
  fontWeight: '600',   // Semi-bold para títulos
  color: colors.theme[theme].text,
};

// ❌ Evitar: Tamanhos aleatórios
const badTextStyle = {
  fontSize: 15.5,      // Use múltiplos padrão (14, 16, 18, etc.)
  lineHeight: 23,      // Line height não proporcional
};
```

### Espaçamento

```typescript
// ✅ Bom: Usar o sistema de espaçamento
const containerStyle = {
  padding: 16,         // Espaçamento padrão
  marginBottom: 20,    // Espaçamento grande
};

// ✅ Bom: Espaçamento entre elementos
const listItemStyle = {
  paddingHorizontal: 16,
  paddingVertical: 12,
  marginBottom: 8,     // Espaçamento pequeno entre items
};

// ❌ Evitar: Valores aleatórios
const badContainerStyle = {
  padding: 13,         // Use valores do sistema (12, 16, 20, etc.)
  marginBottom: 18,    // Use valores padronizados
};
```

### Componentes Theme-Aware

```typescript
// ✅ Bom: Componente que suporta temas
export const CustomCard = ({ children, ...props }) => {
  const { theme } = useTheme();
  
  const cardStyles = {
    backgroundColor: colors.theme[theme].surface,
    borderColor: colors.theme[theme].border,
    borderWidth: 1,
    borderRadius: 8,
    padding: 16,
    ...shadows.light,
  };
  
  return (
    <View style={cardStyles} {...props}>
      {children}
    </View>
  );
};

// ❌ Evitar: Componente com cores fixas
export const BadCard = ({ children, ...props }) => (
  <View
    style={{
      backgroundColor: '#f8f8f8',  // Não muda com o tema
      borderColor: '#e0e0e0',
      borderWidth: 1,
      borderRadius: 8,
      padding: 16,
    }}
    {...props}
  >
    {children}
  </View>
);
```

### Boas Práticas Gerais

#### 1. Sempre usar o hook useTheme
```typescript
// ✅ Correto
const { theme } = useTheme();
const style = styles(theme);

// ❌ Incorreto - assumir tema fixo
const style = styles('light');
```

#### 2. Definir estilos fora do JSX
```typescript
// ✅ Correto
const styles = (theme: ThemeType) => StyleSheet.create({
  container: {
    backgroundColor: colors.theme[theme].background,
  },
});

// ❌ Incorreto - estilo inline
<View style={{ backgroundColor: colors.theme[theme].background }} />
```

#### 3. Usar constantes para valores repetidos
```typescript
// ✅ Correto
const BUTTON_HEIGHT = 44;
const BUTTON_BORDER_RADIUS = 8;

const buttonStyle = {
  height: BUTTON_HEIGHT,
  borderRadius: BUTTON_BORDER_RADIUS,
};

// ❌ Incorreto - valores mágicos
const buttonStyle = {
  height: 44,      // O que representa esse 44?
  borderRadius: 8, // Por que 8?
};
```

#### 4. Componentes reutilizáveis
```typescript
// ✅ Correto - componente genérico
export const ThemedText = ({ variant = 'body', children, style, ...props }) => {
  const { theme } = useTheme();
  
  const textStyles = {
    body: { fontSize: 16, lineHeight: 24, fontWeight: '400' },
    title: { fontSize: 20, lineHeight: 28, fontWeight: '600' },
    caption: { fontSize: 12, lineHeight: 16, fontWeight: '400' },
  };
  
  return (
    <Text
      style={[
        { color: colors.theme[theme].text },
        textStyles[variant],
        style,
      ]}
      {...props}
    >
      {children}
    </Text>
  );
};
```

---

*Documentação atualizada em: Julho 2025*
