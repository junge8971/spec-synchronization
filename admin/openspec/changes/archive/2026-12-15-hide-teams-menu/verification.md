# Проверка реализации hide-teams-menu

## База и изменения

Реализация выполнена в ветке `hide-teams` поверх `e687307`, уже содержащего `MOS-2585-update` / `366ee4f`. Предпосылка подтверждена кодом и тестами: восемь прежних пунктов скрыты, документация видна. Перенос коммитов не потребовался.

Единственное runtime-изменение — `navigation.hidden: true` для `/teams`. Обновлены связанные unit/component-тесты; маршруты, вкладки, API, session/access-логика и зависимости не менялись.

## Выполненные сценарии

- Конфигурация: точный набор девяти скрытых путей в mock/real, сохранённые метаданные teams, обе вкладки, справочники и документация; действующие route-тесты сохраняют регистрацию `/teams` и compatible `/audit`.
- Навигация: desktop/mobile для базового и полного каталога; отсутствие всех девяти скрытых пунктов, заменяющих элементов и фокусируемых целей; порядок видимых пунктов, отсутствие ложной подсветки при прямом `/teams`, активные справочники для реестра/карточки, выбор справочников клавиатурой с закрытием mobile sidebar. Пустая «Эксплуатация» отсутствует, footer документации сохранён. Generic-проверки `hidden: true/false/undefined` и недоступных маршрутов сохранены.
- Настоящий `TeamsPage` с `ApplicationLayout`: `/teams`, `?tab=teams`, `?tab=audit`, заглушка, вкладка «Команды» в содержимом при её отсутствии в sidebar, заголовок, крошки, повторяющиеся query и hash, отсутствие бизнес-запросов. Переключение вкладок, назад/вперёд и fallback неизвестного `tab` сохраняют прежнее поведение.
- Compatible `/audit`, включая `/audit?tab=teams&filter=a&filter=b#details`: принудительный `tab=audit`, `REPLACE`, сохранённые оба `filter` и hash, крошки и возврат сразу к предыдущему адресу без промежуточной записи. Существующий отказ для запрещённого раздела/явной вкладки сохраняется без содержимого teams, альтернативной вкладки или бизнес-запросов; документация доступна.
- Сохранены KB/optional, documentation/help-регрессии и проверки пустой группы после фильтрации существующего доступа.

## Команды

| Проверка                                                                                                                    | Результат                                                                                                                                                                                                                                                                                                                                                                                |
| --------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `yarn test app/shared/config/application-routes.test.ts app/application/model/ab-testing-config.test.ts app/routes.test.ts` | Пройдено: 3 файла, 24 теста.                                                                                                                                                                                                                                                                                                                                                             |
| `yarn test app/widgets/navigation/ui/application-navigation.test.tsx`                                                       | Пройдено: 31 тест.                                                                                                                                                                                                                                                                                                                                                                       |
| `yarn test app/application/ui/menu-only-sections.test.tsx`                                                                  | Пройдено: 42 теста.                                                                                                                                                                                                                                                                                                                                                                      |
| `yarn typecheck`                                                                                                            | Пройдено, включая `react-router typegen`.                                                                                                                                                                                                                                                                                                                                                |
| `yarn lint`                                                                                                                 | Пройдено с `--deny-warnings`.                                                                                                                                                                                                                                                                                                                                                            |
| `yarn test`                                                                                                                 | Первый прогон остановлен (exit 130) после таймаутов в посторонних component-тестах. Полный повтор `yarn test --maxWorkers=3` завершён (exit 1): 260 файлов и 2345 тестов прошли; 1 файл и 3 теста упали из-за macOS `sed`, причина ниже. Таймауты первого прогона не повторились; таймауты и утверждения не менялись. Все 97 целевых проверок включены в успешные тесты полного прогона. |
| `yarn format:check`                                                                                                         | Упало на восьми существующих файлах OpenSpec вне change; список ниже.                                                                                                                                                                                                                                                                                                                    |
| `yarn exec oxfmt --check` для шести изменённых файлов приложения                                                            | Пройдено.                                                                                                                                                                                                                                                                                                                                                                                |
| `yarn build`                                                                                                                | Пройдено после разрешения локального preview-сервера. Первый запуск в sandbox завершился `listen EPERM: operation not permitted 127.0.0.1`. Сохраняется предупреждение о чанках больше 500 kB.                                                                                                                                                                                           |
| `openspec validate hide-teams-menu --strict`                                                                                | Пройдено.                                                                                                                                                                                                                                                                                                                                                                                |
| `git diff --check`                                                                                                          | Пройдено.                                                                                                                                                                                                                                                                                                                                                                                |

Проверены production manifest и фактически отрендеренный граф `build/client/.vite/ab-testing-graph.json`: `/teams` и `/audit` зарегистрированы, соответствующие чанки существуют под `/tsam-panel/assets/`, SPA index использует тот же basename. В графе 149 чанков и 1757 уникальных модулей; отсутствуют `mocks/`, `app/shared/mock/`, local demo и Express.

Три сбоя `app/test/deployment-environment.test.ts` воспроизведены отдельно: существующий Linux entrypoint использует GNU-синтаксис `sed -i`, а macOS `sed` сообщает `sed: -e: No such file or directory`, оставляя asset без подстановки. Скрипт и тест не изменялись.

Восемь существующих нарушений форматирования (совпадают с результатом этапа планирования):

- `openspec/changes/archive/2026-11-03-mos-1569-introductory-help/specs/control-center-shell/spec.md`
- `openspec/changes/archive/2026-11-03-mos-1569-introductory-help/tasks.md`
- `openspec/changes/archive/2026-11-03-mos-1712-dialog-list-condition-search/tasks.md`
- `openspec/changes/archive/2026-11-05-mos-1434-dialog-registry-return-selection/tasks.md`
- `openspec/changes/archive/2026-11-06-mos-1031-skill-audit-history/verification.md`
- `openspec/changes/archive/2026-11-20-refine-assessment-estimate/estimate.md`
- `openspec/changes/archive/2026-11-23-mos-935-skill-registry-and-domain-fixes/verification.md`
- `openspec/changes/mos-1687-1705-dialog-attachments-selection-url/tasks.md`

## Не выполнено

- Интерактивная проверка Playwright MCP: отдельного явного разрешения нет. Не проверялись в браузере desktop/mobile, клавиатура и переход в справочники, прямые teams-вкладки, compatible audit с конфликтующим `tab`, пустая «Эксплуатация» и прежний отказ в доступе. Эти сценарии покрыты unit/component-тестами; это не подтверждает интерактивную проверку или реальную backend-интеграцию.
- Автоматизированные E2E/browser-тесты и внешние UI-окружения не использовались; browser-тесты не создавались и не редактировались.
- `yarn api:check` не запускался: API-типы и контракт не изменялись.

## Итоговый diff

Изменены шесть файлов приложения: одна строка runtime-конфигурации и связанные тесты. Основные specs, конфигурация OpenSpec, старые changes/архивы и правила проверок не менялись. В текущем change обновляется прогресс задач и этот отчёт. Каталог `openspec/` исключён пользовательским глобальным gitignore; артефакты change остаются локальными, настройки игнорирования и git index не менялись.
