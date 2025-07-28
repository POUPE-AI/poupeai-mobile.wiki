# Contas Bancárias - PoupeAI Mobile

## 💰 O que são Contas Bancárias?

As Contas Bancárias no PoupeAI permitem que você organize suas finanças registrando todas as suas contas reais - como conta corrente, poupança, carteira digital, dinheiro físico, etc. É o ponto de partida para um controle financeiro eficiente.

## ✨ O que você pode fazer?

### 📋 **Ver todas suas contas**
Uma lista clara mostrando o nome, descrição e saldo inicial de cada conta que você cadastrou.

### ➕ **Adicionar novas contas**
Registre uma nova conta informando:
- Nome (ex: "Conta Corrente Banco do Brasil")
- Descrição opcional (ex: "Para gastos do dia a dia")
- Saldo inicial (quanto tinha quando começou a usar o app)
- Se é sua conta principal

### ✏️ **Editar contas existentes**
Modifique o nome, descrição ou marque/desmarque como conta principal.

### 🗑️ **Remover contas**
Exclua contas que não usa mais, com confirmação de segurança.

## 🎯 Como funciona na prática?

### Cenário de Uso
Imagine que João tem:
- Conta corrente no BB (conta principal, para salário e gastos)
- Poupança na Caixa (para reserva de emergência)  
- Carteira PicPay (para pequenos gastos)
- Dinheiro na carteira física

No PoupeAI, ele cadastra cada uma dessas "contas" com seus respectivos saldos iniciais. Assim, quando for registrar transações, poderá escolher de qual conta o dinheiro saiu ou entrou.

### Interface Simples
```
📱 Tela: Minhas Contas
┌─────────────────────────────────┐
│ 💳 Conta Corrente BB        ✏️🗑️│
│ Minha conta para o dia a dia    │
│ Saldo inicial: R$ 2.500,00      │
│                                 │
│ 💰 Poupança Caixa          ✏️🗑️│
│ Reserva de emergência           │
│ Saldo inicial: R$ 8.000,00      │
│                                 │
│ 📱 PicPay                  ✏️🗑️│
│ Para compras pequenas           │
│ Saldo inicial: R$ 150,00        │
└─────────────────────────────────┘
```

## 🔧 Recursos Inteligentes

### **Descrições Automáticas**
Se você não escrever uma descrição, o app sugere automaticamente:
- Para conta principal: "Sua conta principal para controle financeiro"
- Para outras contas: "Conta adicional para organização de recursos"

### **Validação Inteligente**
O app verifica se:
- O nome da conta foi preenchido
- O nome não é muito longo (máximo 100 caracteres)
- O saldo inicial não é negativo
- A descrição não excede 500 caracteres

### **Feedback Limpo**
- ✅ Quando tudo dá certo: o modal simplesmente fecha (sem pop-ups desnecessários)
- ❌ Quando há erro: aparece um alerta claro explicando o problema

## 🏗️ Como está organizado?

### Estrutura Técnica Simples
- **Tela Principal**: Lista todas as contas
- **Modal de Criação/Edição**: Formulário único para adicionar ou modificar
- **Conexão com Servidor**: Salva tudo na nuvem automaticamente
- **Cache Inteligente**: Dados ficam disponíveis mesmo offline temporariamente

### Padrões de Design
Seguimos o mesmo visual do resto do app:
- Modo escuro/claro automático
- Botões e cores consistentes
- Animações suaves
- Interface responsiva

## 📊 Integração com Outras Funcionalidades

### **Futuras Conexões**
- **Transações**: Cada gasto/receita será vinculado a uma conta
- **Orçamentos**: Poderá filtrar orçamentos por conta específica
- **Relatórios**: Análises separadas por conta

### **Base Sólida**
A implementação atual já prepara essas integrações futuras, garantindo que o sistema cresça de forma organizada.

## 📚 Documentação Técnica

Para desenvolvedores que querem entender a implementação:

- **[Arquitetura](./Architecture.md)**: Como o sistema foi construído
- **[API](./API-Integration.md)**: Como se comunica com o servidor
- **[Componentes](./Components.md)**: Peças da interface
- **[Interface](./User-Interface.md)**: Experiência do usuário
- **[Dados](./Data-Flow.md)**: Como a informação flui

## ✅ Status Atual

**Funcionalidade Completa e Pronta!**

Todas as operações básicas estão implementadas e testadas:
- ✅ Listar contas
- ✅ Criar nova conta
- ✅ Editar conta existente  
- ✅ Excluir conta
- ✅ Definir conta padrão
- ✅ Validação de dados
- ✅ Tratamento de erros

O sistema está estável e pronto para uso em produção.

## 🏗️ Estrutura Técnica

```
src/
├── components/
│   ├── atoms/AccountListItem/          # Item de lista de conta
│   ├── molecules/BankAccountModal/     # Modal CRUD
│   └── screens/AccountsList/           # Tela principal
├── hooks/useBankAccounts.ts            # Custom hooks React Query
├── services/bankAccounts.ts            # Serviço de API
└── types/accounts.ts                   # Tipos TypeScript
```

## 🔗 Dependências

- **Backend API**: `finances/api/v1/bank-accounts/`
- **React Query**: Cache e mutations
- **React Hook Form**: Gerenciamento de formulários (via Zod)
- **Expo Vector Icons**: Ícones da interface

## 📱 Navegação

A funcionalidade está acessível através da aba "Contas" na navegação principal do aplicativo.

---

## 📄 Próximas Seções

Explore as demais seções para detalhes técnicos específicos:

1. **[Arquitetura](./Architecture.md)** - Padrões, estrutura e decisões técnicas
2. **[API Integration](./API-Integration.md)** - Endpoints, requests e responses
3. **[Components](./Components.md)** - Detalhes dos componentes implementados
4. **[User Interface](./User-Interface.md)** - Fluxos de usuário e design
5. **[Data Flow](./Data-Flow.md)** - Estados, cache e sincronização