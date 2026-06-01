# AppFit

Aplicativo de registro de atividades físicas desenvolvido em .NET MAUI como parte da disciplina Programação para Dispositivos Móveis 2.

## Funcionalidades

- Cadastro de atividades físicas (descrição, data, peso, observações)
- Listagem de atividades cadastradas
- Edição de atividades existentes
- Exclusão de atividades
- Pesquisa de atividades por descrição

## Como funciona

O app utiliza navegação por `TabBar` no `AppShell` com três abas:

1. **Nova Atividade** (`CadastroAtividade`) — formulário com campos de `Entry`, `DatePicker` e botão "Salvar". Ao salvar, a `CadastroAtividadeViewModel` cria um objeto `Atividade` e chama `Insert` (se novo) ou `Update` (se existente) no SQLite, exibindo um alerta de sucesso e navegando para a aba "Minhas Atividades".
2. **Minhas Atividades** (`ListaAtividades`) — `ListView` com `RefreshView` para pull-to-refresh, `SearchBar` para busca, e `ContextActions` para detalhes/excluir. (ViewModel parcialmente implementada.)
3. **Sobre** (`Sobre`) — página estática com informações do app.

Os dados são persistidos localmente em `%APPDATA%/Fit.db3` via SQLite.

### Estrutura do Projeto

```
Models/Atividade.cs                   → Entidade com Id, Descricao, Data, Peso, Observacoes
Helpers/SQLiteDatabaseHelper.cs        → CRUD assíncrono com SQLiteAsyncConnection
ViewModels/CadastroAtividadeViewModel.cs → ViewModel com INotifyPropertyChanged e ICommand
ViewModels/ListaAtividadesViewModel.cs → ViewModel (stub)
Views/CadastroAtividade.xaml(.cs)     → Tela de cadastro
Views/ListaAtividades.xaml(.cs)       → Tela de listagem
Views/Sobre.xaml(.cs)                 → Tela "Sobre"
```

## Conceitos novos aprendidos

1. **MVVM com INotifyPropertyChanged** — implementação do padrão Model-View-ViewModel com propriedades que notificam a UI automaticamente via `PropertyChanged`.
2. **ICommand** — uso de `Command` para vincular ações da UI (botão "Salvar") à lógica da ViewModel, sem eventos no code-behind.
3. **SQLite assíncrono** — `SQLiteAsyncConnection` com operações `InsertAsync`, `UpdateAsync`, `DeleteAsync` e `QueryAsync` para persistência local.
4. **Shell TabBar navigation** — navegação por abas com `TabBar` e rotas absolutas (`Shell.Current.GoToAsync("//MinhasAtividades")`).
5. **Data Binding bidirecional** — binding de `Entry`, `DatePicker` e `Label` às propriedades da ViewModel com `{Binding Propriedade, Mode=TwoWay}`.
6. **RefreshView e ContextActions** — pull-to-refresh e menu de contexto (deslizar/toque longo) em `ListView`.
7. **Lazy Singleton para banco** — `App.Database` com inicialização tardia garantindo uma única instância do helper durante todo o ciclo de vida.
8. **Search com raw SQL** — método `Search` utilizando `LIKE` para filtrar atividades por descrição.
