# Integração com API - Contas Bancárias

## 🌐 Como o App se Comunica com o Servidor

O PoupeAI se conecta com um servidor backend para guardar suas contas bancárias com segurança na nuvem.

## 📡 Como Funciona a Comunicação

### Fluxo Básico
```
📱 Você cria uma conta
    ↓
🔒 App adiciona sua identificação
    ↓
📡 Envia dados seguros para servidor
    ↓
☁️ Servidor salva no banco de dados
    ↓
✅ Retorna confirmação para o app
    ↓
📱 Sua lista se atualiza automaticamente
```

## 🔐 Segurança da Comunicação

### Proteção Automática
- **Criptografia**: Todos os dados são criptografados durante envio
- **Autenticação**: Cada pedido inclui seu token pessoal
- **Verificação**: Servidor confirma sua identidade antes de qualquer ação

### Tratamento de Problemas
O sistema automaticamente:
- **Tenta novamente**: Se a conexão falha
- **Mostra erros claros**: "Sem internet", "Servidor indisponível"
- **Mantém dados locais**: Para você não perder nada

## 📊 Tipos de Operações

### O que o App Pode Fazer no Servidor

**Buscar suas contas**:
- Lista todas as contas que você criou
- Pode filtrar por nome se você quiser buscar algo específico

**Criar nova conta**:
- Envia nome, descrição, saldo inicial
- Servidor valida os dados
- Retorna a conta criada com ID único

**Editar conta existente**:
- Modifica apenas os campos que você mudou
- Servidor atualiza e confirma mudanças

**Excluir conta**:
- Remove permanentemente do servidor
- Só você pode excluir suas próprias contas

## 🔄 Sincronização Inteligente

### Cache Local + Servidor
O app é inteligente sobre quando buscar dados:

**Dados Frescos**: Se você acabou de abrir, usa dados locais
**Dados Antigos**: Busca atualizações do servidor em segundo plano
**Mudanças**: Salva no servidor imediatamente quando você altera algo

### Funcionamento Offline
- **Visualização**: Você sempre vê suas contas, mesmo sem internet
- **Criação/Edição**: Fica "pendente" até ter conexão
- **Sincronização**: Quando volta a internet, sincroniza automaticamente

## ⚡ Performance

### Velocidade Otimizada
- **Cache Inteligente**: Evita buscar dados desnecessariamente
- **Atualizações Parciais**: Só envia o que mudou
- **Compressão**: Dados são comprimidos para economizar banda

### Uso Eficiente de Dados
- Consome pouca internet do seu plano
- Prioriza Wi-Fi quando disponível
- Adapta qualidade da conexão automaticamente

## 🛡️ Validação de Dados

### No App (Antes de Enviar)
- Nome obrigatório e não muito longo
- Saldo deve ser número válido
- Descrição tem limite de caracteres

### No Servidor (Dupla Verificação)
- Confirma que você é o dono da conta
- Verifica novamente se dados estão corretos
- Evita duplicatas ou dados maliciosos

## 📈 Preparação para Futuro

### Recursos Já Prontos no Servidor
- **Busca avançada**: Por nome, banco, tipo de conta
- **Paginação**: Para quando você tiver muitas contas
- **Relatórios**: Análises das suas contas
- **Backup automático**: Seus dados sempre seguros

### Integração com Outras Funcionalidades
O servidor já está preparado para:
- Vincular transações às contas
- Calcular saldos atuais automaticamente
- Gerar relatórios financeiros
- Exportar dados quando necessário
