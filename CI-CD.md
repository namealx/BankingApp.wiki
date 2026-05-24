## Консольные команды запуска тестов в CI/CD Pipeline

```bash
# Запуск полного комплекта тестов на симуляторе iPhone 17 Pro (iOS 26.5)
xcodebuild test \
  -project BankingApp.xcodeproj \
  -scheme BankingApp \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro,OS=26.5' \
  -resultBundlePath TestResults/BankingApp.xcresult \
  -enableCodeCoverage YES