# InvestPlanner 1.0.0

Самостоятельный офлайн-планировщик инвестиций для Android 8.0+.

Исходный проект находится в `InvestPlanner-1.0.0-source.zip`. Архив содержит Kotlin/Compose приложение, описание функций и 22 теста расчётов.

GitHub Actions автоматически распаковывает проект, запускает эти 22 теста и Android lint, собирает подписанный Release APK и проверяет его подпись. Готовый установочный APK находится в ZIP-артефакте `InvestPlanner-1.0.0-APK` успешного запуска.

Постоянный ключ подписи хранится в GitHub Actions secrets: `KEYSTORE_BASE64`, `STORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`. Приватный ключ и пароли в репозитории отсутствуют.

Сертификат SHA-256: `935133CA602B2499AB384916AB20E54D230A09B6D7D366F950EB19060C3AFAA3`.
