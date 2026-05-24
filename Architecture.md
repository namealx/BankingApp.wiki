# Architecture

## Архитектурный паттерн: MVVM

BankingApp построен по паттерну **Model-View-ViewModel (MVVM)**, рекомендованному Apple для приложений на SwiftUI. Паттерн обеспечивает чёткое разделение ответственности и реактивное обновление UI через механизм `@Observable`.
---
┌─────────────────────────────────────────────────────────┐
│                        VIEW                             │
│          (SwiftUI Views — ContentView, LoginView…)      │
└───────────────────┬─────────────────────────────────────┘
│  bindings / actions
┌───────────────────▼─────────────────────────────────────┐
│                    VIEW MODEL                           │
│   (AuthViewModel, AccountViewModel, TransferViewModel…) │
└───────────────────┬─────────────────────────────────────┘
│  calls
┌───────────────────▼─────────────────────────────────────┐
│                    SERVICE                              │
│   (DatabaseManager, SettingsManager)                    │
└─────────────────────────────────────────────────────────┘

---

## UML Диаграммы архитектуры

### Диаграмма пакетов (Package Diagram)
![Package Diagram](https://raw.githubusercontent.com/namealx/BankingApp/main/assets/diagrams/package_diagram.png)

### Диаграмма развертывания (Deployment Diagram)
![Deployment Diagram](https://raw.githubusercontent.com/namealx/BankingApp/main/assets/diagrams/deployment_diagram.png)

---

## Структура каталогов проекта (Tree)

── BankingApp/
│   ├── App/
│   │   └── BankingAppApp.swift
│   ├── Presentation/
│   │   ├── Auth/ (LoginView.swift)
│   │   └── Accounts/ (AccountsView.swift)
│   ├── ViewModels/
│   │   └── AuthViewModel.swift
│   ├── Models/
│   │   └── User.swift
│   └── Services/
│       └── DatabaseManager.swift