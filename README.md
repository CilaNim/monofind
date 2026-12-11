# monofind

Минималистичное веб-приложение для поиска и возврата потерянных вещей (Lost & Found), собранное за один день на хакатоне Workshop 2.

- **Trello Sprint Board:** https://trello.com/b/j1UCvCGH/monofind-workshop-2-hackathon-sprint-1-day
- **Live Demo (GitHub Pages):** https://cilanim.github.io/monofind/

## Возможности (MoSCoW)

- **Must have:** создание объявлений («Потеряно» и «Найдено»), лента с контрастными бейджами, мгновенное удаление, защита от XSS и валидация пустых полей.
- **Should have:** фильтрация по типу и категориям, живой поиск с задержкой 150 мс, смена статуса на «Возвращено», сохранение в `localStorage` и 6 демо-объявлений при первом открытии.
- **Could have:** копирование контакта в один клик, быстрые теги (Quick Chips) в форме, отмена удаления в течение 5 секунд (Undo Toast), горячие клавиши (`/` и `Esc`) и модальное окно о команде и спринте.
- **Won't have:** авторизация, встроенный чат и серверная БД вынесены за рамки 1-дневного спринта. Слой `StorageService` изолирован, поэтому Абдулла сможет переключить его на `fetch`-запросы без переписывания интерфейса.

## Стек

- HTML5, CSS3 (строгая черно-белая палитра без внешних UI-библиотек)
- Vanilla JavaScript (ES6+): Optimistic UI, Event Delegation, Debounced Search, XSS escaping
- PostgreSQL (Supabase REST API) + локальный кэш `localStorage` в слое `StorageService`
- **Админка БД (Supabase Table Editor):** https://supabase.com/dashboard/project/fbtkaocdvtjjzittprre/editor/17656?schema=public

## Команда и правила спринта (Workshop 2)

| Участник | Роль | Зона ответственности |
|---|---|---|
| Назар | Team Lead / PM & Pitcher | Скоуп MoSCoW, координация, питч и деплой |
| Байбол | Frontend | Лента, фильтры, формы, шорткаты и Undo |
| Абдулла | Backend | `StorageService`, демо-данные, валидация, XSS и тестирование |
| Али | Designer | Черно-белая система дизайна, адаптивная сетка и UI-состояния |

Правила процесса: 1-дневный спринт, ежедневный Stand-Up 15-20 минут, правило 1-го часа для эскалации блокеров, 1 карточка = 1 хозяин и ограничение `WIP <= 2` на участника.

## Локальный запуск

Откройте `index.html` в любом современном браузере или поднимите статический сервер:

```powershell
npx serve .
```
