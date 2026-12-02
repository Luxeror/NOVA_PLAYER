# NOVA Player 1.1 — by LokeroN × Claude

## Сборка APK без Android Studio (с ПК, ~5 минут)
1. github.com → New repository → имя `nova-player`, Public, без README/.gitignore → Create.
2. На странице пустого репозитория нажмите «uploading an existing file» и перетащите ВСЁ содержимое
   распакованной папки (app, gradle, .github, *.kts, gradle.properties…).
   Если папка .github не загрузилась — Add file → Create new file, имя `.github/workflows/build.yml`,
   вставьте содержимое из архива.
3. Commit changes → вкладка **Actions** → «Build APK» → ждём зелёную галочку (3–7 мин).
4. Откройте запуск → внизу **Artifacts → NOVA-apk** → скачайте zip → внутри `app-debug.apk`.

## Установка на Android 16
- Скопируйте app-debug.apk на телефон, откройте его, разрешите «Установка из этого источника».
- Play Protect может предупредить о неизвестном приложении → «Всё равно установить».
- Если включён режим «Расширенная защита» (Advanced Protection) — он блокирует установку не из магазина;
  временно отключите его в Настройки → Безопасность.
- При первом запуске разрешите: доступ к аудио (библиотека), микрофон (нужен системе для живого спектра —
  звук с микрофона НЕ записывается), уведомления (управление в шторке).

## Через Android Studio
File → Open → папка проекта → Build → Build APK(s) → app/build/outputs/apk/debug/app-debug.apk
