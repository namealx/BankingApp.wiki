## Консольные команды запуска тестов в CI/CD Pipeline

```bash
# Запуск полного комплекта тестов на симуляторе iPhone 17 Pro (iOS 26.5)
xcodebuild test \
  -project BankingApp.xcodeproj \
  -scheme BankingApp \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro,OS=26.5' \
  -resultBundlePath TestResults/BankingApp.xcresult \
  -enableCodeCoverage YES

# CI / CD

Непрерывная интеграция BankingApp настроена через встроенный инструмент автоматизации **GitHub Actions**. Конфигурационный файл пайплайна расположен по пути `.github/workflows/ios-ci.yml`.

---

## Пайплайн сборки проекта (Workflow Workflow)
<img width="741" height="471" alt="image" src="https://github.com/user-attachments/assets/b130e389-31a6-4f2d-8b23-50e08fb2dcf9" />
---

## Конфигурационный файл автоматизации (`ios-ci.yml`)

```yaml
name: iOS CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-test:
    runs-on: macos-15
    steps:
    - name: Checkout repository
      uses: actions/checkout@v4

    - name: Select Xcode Version
      run: sudo xcode-select -s /Applications/Xcode_26.5.app

    - name: Build Project
      run: xcodebuild build -project BankingApp.xcodeproj -scheme BankingApp -destination 'platform=iOS Simulator,name=iPhone 17 Pro,OS=26.5'