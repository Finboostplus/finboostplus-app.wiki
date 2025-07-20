# 🌟 Visão Geral do FinBoost+

O **FinBoost+** é uma aplicação fullstack desenvolvida para o controle de finanças pessoais e compartilhadas. O sistema permite que usuários gerenciem suas despesas individuais e em grupo de forma intuitiva e eficiente.

## 🏗️ Arquitetura do Sistema

```
┌─────────────────┐    HTTP/REST    ┌─────────────────┐    JPA/SQL    ┌─────────────────┐
│   Frontend      │ ◄─────────────► │    Backend      │ ◄───────────► │   PostgreSQL    │
│   (React)       │                 │  (Spring Boot)  │               │   (Database)    │
│                 │                 │                 │               │                 │
│ • Dashboard     │                 │ • Auth Service  │               │ • Users         │
│ • Groups        │                 │ • Group Service │               │ • Groups        │
│ • Expenses      │                 │ • Expense API   │               │ • Expenses      │
│ • Reports       │                 │ • Reports API   │               │ • Balances      │
└─────────────────┘                 └─────────────────┘               └─────────────────┘
```

## 🚀 Funcionalidades Principais

### 🔐 Autenticação e Segurança
- Login seguro com JWT
- Cadastro simples (email + senha)
- Perfis de usuário personalizáveis
- Controle de acesso por grupo

### 👥 Gerenciamento de Grupos
- Criação de grupos financeiros
- Convite de membros por email ou código
- Visualização de participantes
- Controle de permissões

### 💰 Controle de Despesas
- Registro rápido de gastos
- Divisão automática ou personalizada
- Categorização de despesas
- Histórico de transações

### 📊 Relatórios e Analytics
- Dashboard com resumo financeiro
- Saldos individuais e do grupo

## 🎯 Público-Alvo

### 👫 **Casais**
- Controle conjunto das finanças domésticas
- Transparência nos gastos compartilhados
- Planejamento financeiro a dois

### 👨‍👩‍👧‍👦 **Famílias**
- Gestão do orçamento familiar
- Controle de mesadas e gastos dos filhos
- Planejamento de gastos domésticos

### 👥 **Grupos de Amigos**
- Evitar conflitos sobre dinheiro
- Controle de gastos compartilhados
- Controle de gastos em atividades

## 🔮 Visão Futura

### 🤖 Inteligência Artificial
- **Categorização automática** de despesas
- **Sugestões personalizadas** de economia
- **Alertas preditivos** para gastos atípicos
- **Planejamento financeiro** automatizado

### 📱 Expansão Mobile
- **App** para iOS e Android
- **Notificações push** em tempo real
- **Entrada por voz** para despesas
- **Leitura de QR Code** para pagamentos

---

## 🛣️ Próximos Passos

1. **📋 MVP Atual**: Funcionalidades básicas funcionando
2. **🧪 Beta Testing**: Testes com usuários reais
3. **🚀 Lançamento**: Deploy em produção
4. **📈 Scale**: Expansão de funcionalidades e IA
