# Componentes - Contas Bancárias

## 🧩 Como a Interface Foi Construída

A tela de Contas Bancárias é formada por pequenas peças reutilizáveis que se combinam para criar uma experiência completa.

## 📱 Principais Partes da Interface

### 1. **Lista de Contas** (Tela Principal)
A tela que você vê quando acessa "Minhas Contas":

**O que faz**:
- Mostra todas suas contas em uma lista scrollável
- Cada conta aparece como um "card" com informações básicas
- Botão "+" no topo para adicionar nova conta
- Estados diferentes: carregando, vazio, com dados, erro

**Como funciona**:
- Busca seus dados automaticamente quando abre
- Se não tem contas, mostra tela de boas-vindas
- Lista se atualiza sozinha quando você faz mudanças

### 2. **Item da Lista** (Card de Conta)
Cada conta individual na lista:

**O que mostra**:
- Nome da conta em destaque
- Descrição (ou sugestão automática se vazia)
- Saldo inicial formatado em moeda brasileira
- Botões de editar (✏️) e excluir (🗑️)

**Inteligência automática**:
- Se você não escreveu descrição, sugere uma baseada no tipo
- Conta principal: "Sua conta principal para controle financeiro"
- Outras contas: "Conta adicional para organização de recursos"

### 3. **Modal de Criação/Edição**
Janela que aparece quando você vai criar ou editar uma conta:

**Campos disponíveis**:
- Nome da conta (obrigatório)
- Descrição (opcional)
- Saldo inicial
- Switch para marcar como conta principal

**Validação em tempo real**:
- Mostra erros enquanto você digita
- Nome não pode estar vazio
- Saldo deve ser número positivo
- Mensagens claras do que precisa corrigir

## 🎨 Adaptação Visual

### Temas Automáticos
Todos os componentes se adaptam automaticamente:
- **Modo Claro**: Fundos brancos, textos escuros
- **Modo Escuro**: Fundos escuros, textos claros
- **Seguir Sistema**: Muda conforme seu celular

### Cores com Significado
- **Azul**: Ações principais (criar, salvar)
- **Vermelho**: Ações destrutivas (excluir)
- **Verde**: Valores monetários
- **Cinza**: Informações secundárias

## 🔄 Estados Inteligentes

### Estados de Carregamento
**Primeira vez**:
```
┌─────────────────────────────────┐
│              ⟳                  │
│        Carregando contas...     │
└─────────────────────────────────┘
```

**Lista vazia**:
```
┌─────────────────────────────────┐
│               💳                │
│    Nenhuma conta cadastrada     │
│  Adicione suas contas bancárias │
│    ┌─────────────────────────┐  │
│    │   Criar primeira conta  │  │
│    └─────────────────────────┘  │
└─────────────────────────────────┘
```

**Com dados**:
```
┌─────────────────────────────────┐
│ 💳 Conta Corrente BB        ✏️🗑️│
│ Minha conta principal           │
│ Saldo inicial: R$ 2.500,00      │
└─────────────────────────────────┘
```

## ♿ Acessibilidade

### Para Todos os Usuários
**Deficientes visuais**:
- Screen readers leem tudo corretamente
- Botões têm descrições claras
- Navegação por voz funciona

**Dificuldades motoras**:
- Botões grandes (mínimo 44px)
- Área de toque generosa
- Sem gestos complexos necessários

**Diferentes idades**:
- Texto em tamanho adequado
- Contraste forte entre cores
- Interface simples e intuitiva

## 📐 Design Responsivo

### Diferentes Dispositivos
- **Celulares pequenos**: Layout compacto mas legível
- **Celulares grandes**: Aproveita espaço extra
- **Tablets**: Interface otimizada para tela maior

### Diferentes Orientações
- **Vertical**: Layout padrão otimizado
- **Horizontal**: Se adapta automaticamente

## 🚀 Performance dos Componentes

### Velocidade Otimizada
- **Renderização inteligente**: Só redesenha o que mudou
- **Lista virtual**: Para muitas contas, só mostra as visíveis
- **Imagens otimizadas**: Ícones leves e nítidos

### Uso Eficiente de Memória
- Componentes são criados só quando necessário
- Modal só existe quando está aberto
- Cache automático para elementos reutilizados

## 🔧 Reutilização e Consistência

### Peças Reutilizáveis
Os mesmos componentes são usados em:
- Diferentes telas do app
- Outros módulos (categorias, orçamentos)
- Futuras funcionalidades

### Padrões Consistentes
- **Botões**: Mesmo visual em todo o app
- **Formulários**: Campos padronizados
- **Modais**: Comportamento igual em todas as telas
- **Loading**: Animações consistentes

## 🔮 Preparado para Evolução

### Componentes Flexíveis
Já estão prontos para:
- **Novos campos**: Adicionar informações sem quebrar
- **Novas ações**: Botões extras se necessário
- **Integração**: Com outras partes do sistema
- **Personalização**: Ajustes visuais futuros

### Escalabilidade
- **Muitas contas**: Lista continua rápida
- **Novos tipos**: Suporte a diferentes categorias de conta
- **Mais dados**: Campos adicionais quando necessário
