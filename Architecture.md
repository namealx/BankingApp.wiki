# Architecture

## Архитектурный паттерн: MVVM

BankingApp построен по паттерну **Model-View-ViewModel (MVVM)**, рекомендованному Apple для приложений на SwiftUI. Паттерн обеспечивает чёткое разделение ответственности и реактивное обновление UI через механизм `@Observable`.
---
<img width="610" height="310" alt="image" src="https://github.com/user-attachments/assets/15c94d89-64c3-46ce-b477-01ca278f8574" />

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