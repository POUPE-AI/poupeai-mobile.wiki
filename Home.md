# PoupeAI Mobile

**Aplicativo React Native + Expo para controle financeiro pessoal**

## Sobre o Projeto

PoupeAI Mobile é um aplicativo de gestão financeira pessoal que oferece uma experiência móvel intuitiva e moderna. Desenvolvido com React Native e Expo, integra com sistema de autenticação OAuth/Keycloak e fornece ferramentas completas para controle de gastos, orçamentos, metas e análises financeiras.

### Principais Funcionalidades

- **Dashboard Financeiro**: Visão consolidada de saldos, receitas e despesas
- **Gestão de Transações**: Cadastro e categorização de movimentações financeiras
- **Orçamentos Inteligentes**: Criação e acompanhamento de orçamentos por categoria
- **Metas Financeiras**: Definição e progresso de objetivos de economia
- **Cartões de Crédito**: Controle de limites e faturas
- **Categorização Flexível**: Sistema de cores personalizado para organização
- **Relatórios Visuais**: Gráficos e análises de padrões de gastos
- **Sincronização Multi-dispositivo**: Dados sempre atualizados na nuvem

## Navegação da Documentação

### Para Desenvolvedores
- **[Guia de Desenvolvimento](Development-Guide)** - Setup, configuração e primeiros passos
- **[Arquitetura](Architecture)** - Estrutura técnica e padrões arquiteturais
- **[API e Integração](API-Integration)** - Endpoints, autenticação e hooks
- **[Componentes](Components)** - Visão geral da biblioteca de componentes UI

### Para Designers
- **[Design System](Design-System)** - Cores, tipografia e padrões visuais
- **[Componentes Atoms](Components-Atoms)** - Componentes básicos
- **[Componentes Molecules](Components-Molecules)** - Componentes compostos
- **[Componentes Screens](Components-Screens)** - Telas completas

### Para Product Managers
- **[Funcionalidades](Features)** - Detalhes das funcionalidades do app
- **[Roadmap](Roadmap)** - Próximas features e evolução

## Recursos Técnicos

- **Framework**: React Native 0.76.9 + Expo 52.0
- **Linguagem**: TypeScript 5.3 com tipagem estrita
- **Navegação**: Expo Router 4.0 (file-based routing)
- **Estado**: React Query 5.83 + Context API
- **Autenticação**: OAuth2 + PKCE via Keycloak
- **UI**: Atomic Design + Sistema de temas (light/dark/auto)
- **Performance**: Cache inteligente, lazy loading, optimistic updates

## Quick Start

### Pré-requisitos
```bash
# Instalar Node.js 18+, Expo CLI e dependências de desenvolvimento
npm install -g @expo/cli
```

### Configuração
```bash
# Clone e instale dependências
git clone https://github.com/POUPE-AI/poupeai-mobile.git
cd poupeai-mobile
npm install

# Configure variáveis de ambiente
cp .env.example .env
# Edite .env com suas configurações do Keycloak e API
```

### Desenvolvimento
```bash
# Inicia o servidor de desenvolvimento
npm start

# Para plataformas específicas
npm run android  # Android
npm run ios      # iOS
npm run web      # Web
```

## Estrutura do Projeto

```
poupeai-mobile/
├── app/                    # Roteamento (expo-router)
│   ├── _layout.tsx        # Providers raiz (Auth, Theme, Query)
│   ├── login.tsx          # Tela de login OAuth
│   └── (drawer)/          # Área autenticada
│       └── (tabs)/        # Navegação principal
├── src/
│   ├── components/        # UI Components (Atomic Design)
│   ├── contexts/          # React Contexts (Auth, Theme)
│   ├── hooks/             # Custom Hooks de integração
│   ├── services/          # Camada de API
│   ├── types/             # Definições TypeScript
│   └── utils/             # Utilitários e helpers
└── assets/                # Recursos estáticos
```

## Arquitetura em Resumo

### Organização de Componentes (Atomic Design)

**Atoms**: Elementos básicos reutilizáveis
- Button, Text, FormField, ActionButton
- Focados em uma única responsabilidade

**Molecules**: Combinações funcionais
- TransactionsList, BudgetModal, CategoryModal
- Encapsulam lógica específica mas reutilizável

**Screens**: Telas completas
- Dashboard, Transactions, Budgets, Profile
- Específicas para cada rota da aplicação

### Fluxo de Dados

```
User Action → Component → Custom Hook → React Query → API Service → Backend API
```

## Como Contribuir

### Para Desenvolvedores
1. **Fork** o repositório
2. **Clone** sua fork localmente
3. **Crie uma branch** para sua feature (`git checkout -b feature/nova-funcionalidade`)
4. **Commit** suas mudanças seguindo Conventional Commits
5. **Push** para sua branch (`git push origin feature/nova-funcionalidade`)
6. **Abra um Pull Request** com descrição detalhada

### Reportar Issues
- Use os templates de issue no GitHub
- Inclua passos para reproduzir bugs
- Adicione screenshots quando relevante
- Especifique ambiente (iOS/Android/versão)

## Suporte

### Documentação
- **Home**: Visão geral e quick start
- **Development Guide**: Detalhes técnicos aprofundados
- **Components**: Catálogo completo de componentes
- **API Reference**: Endpoints e integração

### Contato
- **GitHub Issues**: Para bugs e feature requests
- **GitHub Discussions**: Para dúvidas e discussões
- **Email**: developer@poupeai.com

## Status do Projeto

- **Versão Atual**: 1.0.0
- **Status**: Em desenvolvimento ativo
- **Plataformas**: iOS, Android
- **Última Atualização**: Julho 2025

## Licença

Este projeto está licenciado sob a **MIT License**. Veja o arquivo [LICENSE](https://github.com/POUPE-AI/poupeai-mobile/blob/main/LICENSE) para detalhes.

---

**Desenvolvido pela equipe POUPE.AI**

*Para começar, recomendamos ler o [Guia de Desenvolvimento](Development-Guide) e depois mergulhar nos guias específicos conforme sua necessidade.*
