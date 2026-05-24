---

### 7. Файл `Testing.md` (Для задачи #30)
```markdown
# Testing

Тестирование BankingApp выполняется с помощью фреймворка **XCTest** (Xcode 26.5). Проект содержит два таргета: `BankingAppTests` (Unit-тесты) и `BankingAppUITests` (UI-тесты).

---

## Тест-план (Unit-тесты)

| ID | Компонент | Тест | Ожидаемый результат |
| :--- | :--- | :--- | :--- |
| UT-1.1 | `AuthViewModel` | `testLoginSuccess` | При верных логине/пароле `isAuthenticated == true` |
| UT-1.2 | `AuthViewModel` | `testLoginFailure` | При неверном пароле `errorMessage != nil` |
| UT-2.1 | `AccountViewModel`| `testFetchActiveAccounts`| Возвращаются только открытые счета, закрытые скрыты |
| UT-3.1 | `TransferViewModel`| `testInsufficientFunds`| Списание блокируется, генерируется ошибка валидации |

---

## Консольные команды запуска тестов в CI/CD Pipeline

```bash
# Запуск полного комплекта тестов на симуляторе iPhone 17 Pro (iOS 26.5)
xcodebuild test \
  -project BankingApp.xcodeproj \
  -scheme BankingApp \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro,OS=26.5' \
  -resultBundlePath TestResults/BankingApp.xcresult \
  -enableCodeCoverage YES