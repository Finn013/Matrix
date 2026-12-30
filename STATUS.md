# STATUS — Matrix (памятка для агентов и разработчиков)

Обновлено: 2026-12-30. Версия в коде: `SHELL_VERSION='0.10.0'` (Matrix.html:299). Последний релиз: v0.10.0 (2026-12-28, `Matrix.apk`, `Matrix.html`).
Всё ниже проверено по коду репозитория; что не проверено — помечено.

## Назначение
Matrix — оболочка (shell) в одном HTML-файле: внутри живут заметки **Quartz** (встроены) и подключаемые модули Finn013 — **Geode**, **Opal**, **Zircon**, **Toolkeeper13**. Модули не вшиты: скачиваются из каталога как HTML, хранятся в IndexedDB, запускаются в `<iframe>`. Оболочка даёт общую тему, главный экран со сводками, единые настройки синхронизации, сейф для токенов, «хранилища» (GitHub или Google Диск).

## Стек
- Чистый HTML/CSS/JS, без сборщика и зависимостей. Один файл `Matrix.html` (~1,38 МБ, 1348 строк).
- Web Crypto: AES-GCM, ключ из пароля через PBKDF2 (250 000 итераций), `deriveKey` — Matrix.html:335.
- IndexedDB `mx_modules` (Matrix.html:345) — установленные модули (html, sha256, версия, prev для отката).
- localStorage `mx_shell_v1` (Matrix.html:320) — состояние оболочки `S` (тема, вкладки, секции, каталог, хранилища…).
- Google Диск: OAuth-клиент + воркер Cloudflare `zsync.finn013.workers.dev` (Matrix.html:1081). Код воркера **не в этом репозитории**.
- Android-сборка (`Matrix.apk`, есть офлайн-диктовка Vosk) публикуется в релизах, но **исходников Android-обёртки в репозитории нет**. Распознаётся по `appassets.androidplatform.net` или UA `MatrixAndroid/` (`isApk`, ~строка 1086).

## Карта файлов
| Путь | Что внутри |
|---|---|
| `Matrix.html` | Всё приложение. Источник для релиза. |
| `docs/index.html` | Копия `Matrix.html` для GitHub Pages; отличается только тегами `<link rel="manifest">`, `apple-touch-icon`, `icon` (~строка 185). |
| `docs/manifest.webmanifest`, `docs/icon-*.png`, `docs/apple-touch-icon.png` | PWA-манифест и иконки для Pages. |
| `assets/icon.png` | Иконка для README. |
| `README.md` | Описание RU/EN, таблица загрузок. |

### Внутренняя карта `Matrix.html`
- стр. 1–169: CSS; 169: разметка `#app`.
- стр. 170: `<script type="text/plain" id="quartz-b64">` — **встроенная копия Quartz в base64** (~1,15 МБ). Метаданные: `QBUILTIN={version:"1.7.0", sha256, size}` (стр. 301). Это Matrix-сборка Quartz с контрактом postMessage (`QUARTZ_VERSION='1.7.0'`), не равная файлу из репо Quartz.
- стр. 171–~296: `gsync.js` — клиент Google Диска через воркер zsync, имитирует часть GitHub REST (contents/commits); строка подключения `zg;хост;id;файл.json`.
- стр. 297+: основной код оболочки:
  - 299–312: `SHELL_VERSION`, иконки (webp base64), `QBUILTIN`, `RAW`, `DEFAULT_CATALOG_URL`, `BUILTIN_CATALOG`.
  - 320–330: состояние `S`/`DEF`, `SECRETS`, `MASTER`.
  - 335–360: крипто (`deriveKey`, `sealSecrets`, `openVault`), IndexedDB модулей, миграции (id `tables` → Geode).
  - 365–432: каталог и обновления (`loadCatalog`, `installEntry`, `installFromFile`, `checkUpdates` 401, `updateOne`, `rollback`).
  - 434–450: кадры модулей (`frameFor`, `preloadFrame`, `post`). Quartz → `srcdoc` из base64; модули → `srcdoc=m.html` в sandbox (`allow-scripts allow-forms allow-popups allow-modals allow-downloads`); `kind:'site'` → `src=url`.
  - 456: `HS_RUNTIME` — скрипт, внедряемый в кадр модуля: прячет собственный UI синхронизации модуля («настраивается в Matrix»).
  - 519–560: **контракт модуля (postMessage)**, обработчик `message` (стр. 526).
  - 562–573: `DIRECT` — прямое чтение/запись настроек синхронизации модулей в их localStorage (`paperloom_db_v1` Quartz, `opal_state` Opal, `uhabr2_conn` Zircon, `toolkeeper13_cloud_v1` Toolkeeper; Geode — через `data.enc.json`-строку).
  - 609–700: строки подключения (`parseConn` 609: `owner/repo;файл;токен[;ветка]`), пакет всех подключений `mx:` / зашифрованный `mxe` (`encodeMxe` 639), экспорт/импорт настроек (`exportAll` 697, формат `matrix-settings` v1, опц. шифрование).
  - 735+: интеграция Opal (разблокировка, синк по кнопке `#syncChip`).
  - ~800–1075: рендер главной, вкладки, быстрые заметки (через Quartz), сводки.
  - 1081–1300: **хранилища** (0.10.0): `storesInit` 1096 (миграция старых строк в первое хранилище GitHub), `syncStore` 1187, Google-подключение (`gConnect`, `loadGsi`), восстановление.
  - 1327: `lockScreen`, далее старт кадров.

## Контракт оболочка ↔ модуль (postMessage)
Модуль → оболочка: `mx-hello {version, caps[]}`, `mx-summary {title, items[], counts, sync, qnote}`, `mx-open {page}`, `mx-qnote-result`, результаты синка.
Оболочка → модуль: `mx-theme`, `mx-action`, `mx-sync`, `mx-data`.
Права (`caps`) — `theme, sync, summary, action, qnote, back, data`. Расширенный доступ только у `quartz` и модулей `kind:'finn'`.
**Важно:** из репозиториев модулей `mx-hello` отправляет только Matrix-сборка Quartz. Geode/Opal/Zircon/Toolkeeper13 контракт не реализуют — Matrix работает с ними через `DIRECT` (их localStorage, один origin в srcdoc) и `HS_RUNTIME`.

## Как запустить / собрать
- Открыть `Matrix.html` в браузере — работает сразу.
- Pages: https://finn013.github.io/Matrix/ (из `docs/`). После правки `Matrix.html` вручную синхронизировать `docs/index.html` (те же байты + 3 тега `<link>`).
- Обновить встроенный Quartz: заменить base64 в стр. 170 и `QBUILTIN` (version/sha256/size). Скрипта сборки в репо нет.
- APK собирается вне репо (не проверено как).

## Что работает (по коду)
- Установка/обновление/откат/удаление модулей из каталога или из файла, проверка sha256.
- Общая тема/акцент/размер шрифта, рассылка в модули.
- Главная: секции (Quartz, сводки, модули, заметки, синк), быстрые заметки в Quartz.
- Сейф: секреты в памяти, на диске шифруются общим паролем (или хранятся открыто — `mx_secrets_plain`).
- Хранилища 0.10.0: GitHub и Google Диск (через zsync), несколько хранилищ, основное хранилище, выбор модулей для синка, шифрование файла.
- Экспорт/импорт всех настроек, единая строка подключений.

## Незавершённое / риски / баги
1. **Каталога нет:** `DEFAULT_CATALOG_URL = raw…/Finn013/MatrixApp/main/catalog.json` (стр. 304) → 404, репозитория `MatrixApp` нет. Всегда работает запасной `BUILTIN_CATALOG` (стр. 306–312); там устаревшие sha/версии (Zircon 1.7.2, Toolkeeper 1.0.5, Geode 423670 байт). В этом режиме обновление определяется сравнением sha скачанного файла, обновление самой оболочки (`CAT.shell`) не работает.
2. **Риск для Quartz:** запись `quartz` в каталоге указывает на `Quartz/main/docs/index.html` — это самостоятельная сборка 1.1.2-mx.1 **без** контракта Matrix. `checkUpdates` (стр. 414–417) после изменения этого файла предложит «обновить» Quartz, и встроенный 1.7.0 заменится версией без `mx-hello` (сводки, быстрые заметки, синк через оболочку перестанут работать). Откат есть (`rollback`). Нужно публиковать Matrix-сборку Quartz отдельно (или catalog.json с правильным url).
3. **PWA без офлайна:** в `docs/` нет `sw.js`, в коде нет `serviceWorker.register` — на iPhone/Mac страница не работает без сети (в отличие от Quartz/Opal/Zircon/Toolkeeper).
4. Исходники Android-обёртки, воркера zsync и скрипта упаковки Quartz в base64 не в репо — без них APK и Google-синк не воспроизвести.
5. Версии в README («0.7.1»-эпохи) уже не описывают хранилища/Google Диск.
6. TODO/FIXME в коде нет.

## Связанные репозитории
- **Quartz** — встроен (base64, Matrix-вариант 1.7.0); ключ данных `paperloom_db_v1`.
- **Geode** — модуль id `tables` (бывший репо `Finn013/Matrix` переименован в Geode 2026-12-09; id сохранён ради совместимости).
- **Opal**, **Zircon**, **Toolkeeper13** — модули, грузятся с `raw.githubusercontent.com/Finn013/<repo>/main/docs/index.html`. Поэтому **`docs/index.html` модулей — публичный API для Matrix**: ломать его нельзя.
- **Hypervault** (не в этом наборе) — формат `.hvx`, общий с Zircon.

## Соглашения / подводные камни
- Интерфейс и комментарии на русском. Коммиты: «Matrix X.Y.Z: что сделано».
- Один файл — правки точечные; строки очень длинные (стр. 170 — 1,15 МБ), не открывать её целиком в редакторе/контексте.
- Токены пользователей никогда не вшиваются в файл; хранятся в сейфе (`SECRETS`).
- id модулей нельзя переименовывать (под ними данные пользователей).
