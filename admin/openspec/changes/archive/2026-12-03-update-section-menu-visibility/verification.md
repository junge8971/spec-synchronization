# Проверка реализации update-section-menu-visibility

Дата: 2026-12-03. Ветка: `MOS-2585-update`.

## Реализовано

- В существующих descriptors скрыты `/reports`, `/metrics`, `/sandbox`; у `/docs` удалён `hidden`. Ровно восемь скрытых пунктов одинаковы в mock/real. Маршруты, compatible-пути, названия, группы, иконки и доступность по прямым ссылкам сохранены.
- Возвращён штатный footer документации без изменения sidebar или dropdown. Component-тесты используют настоящий `DocumentationMenu` и `DocumentationPage`: первые шесть статей в порядке каталога, «Все разделы», basename, выбранная статья, активность при query, неизвестная статья, пустой поиск и восстановление с сохранением фокуса.
- Проверены базовое и полное desktop/mobile меню, порядок видимых ссылок, отсутствие скрытых элементов и заменяющих их элементов, состав фокусируемых целей, клавиатурное открытие, Escape и возврат фокуса, закрытие dropdown/sidebar при выборе статьи. Сохранены generic-проверки `hidden: true/false/undefined`, пустых групп и пояснения отсутствующего маршрута.
- Сохранены прямые KB/optional-пути, заголовки, крошки, `tab`, повторяющиеся query, hash и REPLACE compatible URL. Реальные route-модули Reports/Dashboard/Sandbox проверены отдельно с прежним `PlaceholderPage` и без вызовов `fetch`. Проверены видимые диалоги и пустая «Аналитика» после существующей фильтрации.
- Документация доступна через sidebar и ссылку отказа подтверждённому пользователю без бизнес-прав. Запрещённое содержимое не монтируется, запросы не выполняются; прежний recovery-сценарий `/api-registry` сохранён отдельно.
- Второй шаг справки предлагает открывать навыки и поверхности. Проверены три шага, действующая кнопка документации, ручное повторное открытие, Escape, возврат фокуса, сохранённый ключ `control-center-help-seen:1` и отсутствие повторного автопоказа. Версия `1`, логика хранения и существующие hook-тесты, включая недоступный localStorage, сохранены.

## Пройденные проверки

| Команда                                                                                                                                             | Результат                                                                                           |
| --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `yarn typecheck`                                                                                                                                    | Пройдено: route typegen и TypeScript                                                                |
| `yarn lint`                                                                                                                                         | Пройдено без предупреждений                                                                         |
| `yarn build`                                                                                                                                        | Пройдено при повторе с разрешением локального preview-сервера; SPA `build/client/index.html` создан |
| `openspec validate update-section-menu-visibility --strict`                                                                                         | Пройдено                                                                                            |
| Целевой `yarn test` по конфигурации, routes, navigation, documentation-entry-points, menu-only-sections, introductory-help и каталогам документации | 10 файлов, 133 теста пройдено на итоговом коде                                                      |
| Форматирование изменённых файлов и этого change                                                                                                     | Пройдено                                                                                            |
| `git diff --check`                                                                                                                                  | Пройдено                                                                                            |

Целевой запуск:

```sh
yarn test app/shared/config/application-routes.test.ts app/application/model/ab-testing-config.test.ts app/routes.test.ts app/widgets/navigation/ui/application-navigation.test.tsx app/application/ui/documentation-entry-points.test.tsx app/application/ui/menu-only-sections.test.tsx app/widgets/header/ui/introductory-help/use-introductory-help.test.ts app/entities/documentation app/pages/documentation app/widgets/documentation
```

Production manifest проверен чтением сгенерированного `manifest-*.js`: `reports`, `metrics`, `sandbox`, `docs`, `dashboard`, `documentation` зарегистрированы, URL модулей начинаются с `/tsam-panel/`. Эти же пути сохранены в route typegen. SPA-документ сохраняет пути ресурсов с basename.

Сгенерированный module graph не содержит `mocks/` и `local-mock-controls`; оставшийся `ApplicationMockTools` в production является функцией с `return null`, что дополнительно подтверждено читаемой server-сборкой. Бизнес-содержимое заглушек не расширено. Сборка сообщает о существующих chunks больше 500 kB; настройки и пороги не менялись.

Первый sandbox-запуск `yarn build` собрал client/server, но завершился ошибкой `listen EPERM 127.0.0.1` при запуске preview-сервера React Router, также сообщив `EMFILE` от watcher. Повтор с разрешённым запуском локального сервера завершился с кодом 0. Browser-проверки при этом не выполнялись.

## Упавшие проверки вне изменений

- `yarn test`: 261 файл пройден, 1 упал; 2318 тестов пройдено, 3 упали. Все ошибки — прежний `app/test/deployment-environment.test.ts`, использующий Linux-команду `sed -i` из `.maki/docker/frontend/entrypoint-prod.sh` на macOS. Отдельный повтор этого файла дал 2 passed / 3 failed; воспроизведение скрипта в временном каталоге подтвердило `sed: -e: No such file or directory`. Эти файлы не изменены. После итогового дополнения отдельной optional-регрессии повторён весь затронутый набор: 133/133 пройдено.
- `yarn format:check`: прежние девять OpenSpec-файлов вне change. Тот же список был зафиксирован на этапе планирования; файлы не исправлялись:
  - `openspec/changes/archive/2026-11-03-mos-1569-introductory-help/specs/control-center-shell/spec.md`
  - `openspec/changes/archive/2026-11-03-mos-1569-introductory-help/tasks.md`
  - `openspec/changes/archive/2026-11-03-mos-1712-dialog-list-condition-search/tasks.md`
  - `openspec/changes/archive/2026-11-05-mos-1434-dialog-registry-return-selection/tasks.md`
  - `openspec/changes/archive/2026-11-06-mos-1031-skill-audit-history/verification.md`
  - `openspec/changes/archive/2026-11-20-refine-assessment-estimate/estimate.md`
  - `openspec/changes/archive/2026-11-23-mos-935-skill-registry-and-domain-fixes/verification.md`
  - `openspec/changes/mos-1687-1705-dialog-attachments-selection-url/tasks.md`
  - `openspec/specs/control-center-shell/spec.md`

## Не выполнено

- Интерактивная проверка Playwright MCP, автоматизированные browser/E2E-тесты и внешние UI-окружения не запускались: отдельного явного разрешения пользователя нет. Общее разрешение из runtime-контекста OpenSpec уступает переданным пользователем `AGENTS.md` и условиям этого change. Desktop/mobile, клавиатура, Escape, статьи, «Все разделы», закрытие меню, URL, поиск и справка проверены component-тестами; это не подтверждает интерактивную browser-проверку или реальную backend-интеграцию.
- `yarn api:check` не запускался: API-типы и контракты не менялись.

## Итоговое ревью

Просмотрен полный diff: в приложении изменены только четыре признака видимости и одна строка справки; остальные изменения — связанные unit/component-тесты, tasks и этот отчёт. Новых зависимостей, API/auth-расширений, условий по контуру, исключений правил и ослабления утверждений нет. Общий sidebar, routing и хранение справки не изменены. Основные specs, конфигурация OpenSpec, прежние changes и архивы не редактировались. Синхронизация и архивирование не выполнялись.

Каталог `openspec/` по-прежнему исключён пользовательским глобальным gitignore: отметки задач и отчёт сохранены локально. Git index и настройки игнорирования не менялись.
