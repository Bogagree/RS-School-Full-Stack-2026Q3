---
name: solve-core-js-local
description: >-
  Solve one local RS School core-js fork for Dmitry Bogatyrev (GitHub: Bogagree).
  Use when he invokes solve-core-js-local, /solve-core-js-local, or asks to
  solve core-js-functions, core-js-promises, or core-js-dates in the local IDE.
  Work in the existing local clone and keep its commit history.
---

# Локальное решение core-js

Вход: имя одного репозитория, `core-js-functions`, `core-js-promises` или `core-js-dates`. Без имени код не начинать: спросить, какой из трёх.

Скилл решает задание в уже существующем локальном клоне. Требования брать из README этого клона, из комментария над функцией и из её теста. Чего там нет, не добавлять.

Дмитрий утверждает каждый коммит. Один шаг — одна ещё не сделанная функция. Коммит и пуш только после отдельного «можно коммитить» на этот шаг.

## Где работать

Локальные клоны на машине Дмитрия:

- `C:\Users\Bogatyrev\Desktop\Projects\core-js-functions`
- `C:\Users\Bogatyrev\Desktop\Projects\core-js-promises`
- `C:\Users\Bogatyrev\Desktop\Projects\core-js-dates`

Если корень открытого окна уже этот репозиторий, работать в нём.

Если папки нет, остановиться и написать об этом. Не клонировать репозиторий заново и не решать копию с GitHub: в локальной папке может быть история, которой нет на GitHub.

## История коммитов

- Не создавать новый репозиторий и не копировать файлы во второй.
- Не делать squash, rebase, amend, reset, filter-repo и force-push.
- Новые коммиты класть сверху текущей ветки локального клона.
- Чужие и уже существующие коммиты не переписывать.
- Незакоммиченные локальные правки не откатывать. Если они мешают шагу, остановиться и показать их.
- Не менять `git config`.
- Не подтягивать upstream, пока Дмитрий отдельно не попросил. Если попросил, только merge, не rebase.

## Что говорят README

Общее для трёх форков:

- Писать решение только в файле задания. Входящие параметры раскомментировать. Строку `throw new Error('Not implemented')` у сделанной функции убрать.
- Пока функция бросает `Not implemented`, её тест пропускается. Неверная реализация — падающий тест.
- Проверка: `npm test`. Скрипт сначала гоняет eslint по `./src`, потом mocha. Любая ошибка или предупреждение eslint даёт 0 баллов. `noInlineConfig: true`, поэтому отключать правила комментариями нельзя.
- Зависимости ставить через `npm install`, только если ещё нет `node_modules`. Lockfile и `package.json` не менять.
- Код должен выполняться на Node.js 22. Не использовать возможности новее Node 22.
- Каждый тест должен уложиться в 30 секунд. Зависший тест — сначала искать бесконечный цикл.
- Переводы строк в репозитории — LF, как в `.editorconfig`. На Windows не переписывать файл в CRLF. Если eslint ругается на переводы строк, запустить `npm run lint:fix` и проверить, что правка не разъехалась по всему файлу.
- Pull request с ответами в `rolling-scopes-school` не открывать. В README это запрещено.
- Сдача — вручную в [rs app](https://app.rs.school/), кнопкой Submit. Сам Submit не нажимать и ссылку курса из README не угадывать: в форках promises и dates указан старый `rs-2023-q4`.

Имена заданий в rs app, как в README: Core JS Functions, Core JS Promises, Core JS Dates.

## Какой файл решать

| Репозиторий | Файл | Функции сверху вниз |
| --- | --- | --- |
| `core-js-functions` | `src/functions-tasks.js` | `getCurrentFunctionName`, `getFunctionBody`, `getArgumentsCount`, `getPowerFunction`, `getPolynom`, `memoize`, `retry`, `logger`, `partialUsingArguments`, `getIdGeneratorFunction` |
| `core-js-promises` | `src/core-js-promises-tasks.js` | `getPromise`, `getPromiseResult`, `getFirstResolvedPromiseResult`, `getFirstPromiseResult`, `getAllOrNothing`, `getAllResult`, `queuePromises` |
| `core-js-dates` | `src/core-js-dates-tasks.js` | `dateToTimestamp`, `getTime`, `getDayName`, `getNextFriday`, `getCountDaysInMonth`, `getCountDaysOnPeriod`, `isDateInPeriod`, `formatDate`, `getCountWeekendsInMonth`, `getWeekNumberByDate`, `getNextFridayThe13th`, `getQuarter`, `getWorkSchedule`, `isLeapYear` |

Перед функцией прочитать её JSDoc и только её тест в `test/`. Если тест строже комментария, верен тест. Учебные ссылки в шапке файла открывать, когда без них неясен API.

Не менять `test/`, `extensions/`, `.eslintrc.js`, `.prettierrc`, `.editorconfig`, `package.json`, `package-lock.json`.

## Запреты внутри функций

В `core-js-promises` и `core-js-dates` тест вызывает `extensions/forbidden.js`: в исходнике готовой функции не должно быть `//` и `*/`. Комментарий над функцией трогать не нужно, он вне тела. В `core-js-functions` такой проверки нет.

`queuePromises`: в комментарии к функции и в тесте запрещены статические методы `Promise.all`, `Promise.allSettled`, `Promise.any`, `Promise.race`. Проверка ищет эти строки в исходнике функции. Цепочку писать вручную, в порядке массива, а не в порядке завершения промисов.

Для `core-js-dates` решение не должно зависеть от часового пояса машины, когда вход — строка UTC или ISO. В README прямо сказано: локально тесты могут быть зелёными, а на сервере нет, потому что пояс другой. `getTime` получает уже собранный `Date` через локальный конструктор; методы выбирать по тому, как устроен тест этой функции.

## Один шаг

1. Открыть локальный клон и прочитать README, если этот репозиторий ещё не читался в текущем разговоре.
2. Найти первую функцию сверху, которая всё ещё бросает `Not implemented`. Если таких нет, прогнать `npm test` и остановиться: задание в файле закрыто, Submit не нажимать.
3. Реализовать только её.
4. Запустить `npm test`. Показать, какой тест стал зелёным и что eslint чистый.
5. Показать diff. Остановиться и ждать «можно коммитить» или правку.
6. После одобрения: один коммит в текущую ветку. Сообщение на английском, в повелительном наклонении, по имени функции. В коммите только файл задания. Пуш в `origin` этой ветки, без force-push.
7. Следующую функцию не начинать, пока этот коммит не запушен или Дмитрий не сказал пропустить коммит.

Не делать несколько функций одним коммитом. Не менять сообщение уже созданного коммита.
