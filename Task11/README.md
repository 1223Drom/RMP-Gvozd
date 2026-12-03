# Dependency Lab — практическая работа №11

Полигон по управлению зависимостями Flutter: Pub, SemVer, локальные и Git-пакеты,
разрешение конфликтов, кодогенерация, нативные плагины, лицензии и CI.

## Структура

```
app/                       Flutter-приложение, 5 экранов = 5 тем
packages/                  монорепозиторий (6 пакетов)
  core_utils/              чистый Dart-пакет
  my_math/                 чистый Dart-пакет
  ui_kit/                  Flutter-пакет → core_utils по path
  api_client/              Flutter-пакет на dio
  internal_widgets/        пакет для publish --dry-run (+ example/)
labs/
  01_semver/               диапазоны, pin, any, pre-release, platforms
  02_sources/              git / path / hosted сниппеты
  04_codegen/              замеры и описание генераторов
  05_native/               Gradle, Podfile, Info.plist, Firebase, Maps
  cases/
    case_intl/             конфликт intl 0.18/0.19 + фикс
    git_source/            рабочий Git-пакет по тегу
    git_conflict/          конфликт двух Git-ref + фикс
    downgrade/             pub upgrade против pub downgrade
    codegen_stack/         auto_route + retrofit + injectable + drift + flutter_gen
docs/                      отчёт, карта заданий, шпаргалка, окружение, лицензии
ci/                        GitHub Actions, dependabot, скрипты
```

## Быстрый старт

Проект на `D:`, потому что на `C:` нет свободного места.

```powershell
$env:PUB_CACHE = "D:\pub-cache"

cd D:\flutter_dependency_lab
dart pub get
dart run melos bootstrap

cd app
dart run build_runner build
flutter analyze
flutter test
flutter build web
```

## Что проверено в этом окружении

| Проверка | Результат |
|---|---|
| `flutter pub get` | ok |
| `dart run melos bootstrap` | 6 пакетов |
| `build_runner` в `app` | `product.g.dart`, `user.freezed.dart` |
| `build_runner` в `codegen_stack` | 24 выхода, 5 генераторов |
| `flutter analyze` (app / codegen_stack) | 0 issues / 0 issues |
| `flutter test` | 2 + 1 тест |
| `dart test` (core_utils, my_math) | 4 + 3 теста |
| `flutter build web` | built `build/web` |
| `pub get --offline` | ok |
| `publish --dry-run` | 0 warnings |
| Git-пакет по тегу | `remote_analytics 1.0.0 ... at 695640` |
| Конфликт `intl` | `version solving failed` → override работает |
| Конфликт Git-ref | ошибка → override работает |
| `pub downgrade` | dio 5.11.1 → 5.0.0 |
| `flutter_oss_licenses` | 140 записей |
| `check_generated.ps1` | OK |

Заблокировано окружением: `flutter build apk` (Gradle/SSL, лицензии SDK) и
`--analyze-size` (нужен Developer Mode или Android SDK).

## Документы

1. `docs/00_REPORT.md` — шаблон отчёта.
2. `docs/TASKS_MAP.md` — карта всех 50 заданий со статусами.
3. `docs/ENVIRONMENT.md` — 11 ограничений окружения и обходы.
4. `docs/CHEATSHEET.md` — команды Pub и Melos.
5. `docs/SECURITY.md` — уязвимости, лицензии, supply chain.
6. `docs/LICENSES.md` — результаты аудита лицензий.
