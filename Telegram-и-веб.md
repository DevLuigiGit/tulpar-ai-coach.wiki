# Telegram и веб

У коуча три интерфейса поверх одного сервиса: веб-приложение, Telegram-бот и то же веб-приложение внутри Telegram (Mini App). Всё идёт через одни и те же сценарии в [`service.py`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/tulpar_ai/service.py), поэтому ответ, эскалация и черновик выглядят одинаково везде.

> На этой странице описана сборка из `main` — она же развёрнута на публичном демо.

## Веб-приложение

Vite + React, [`web/`](https://github.com/DevLuigiGit/tulpar-ai-coach/tree/main/web). Собирается в том же Docker-образе и отдаётся FastAPI с того же адреса: https://coach-production-18ca.up.railway.app.

**Клиент:**
- чат с коучем: текст, фото еды, голосовое;
- карточка еды: блюда из каталога, граммы можно поправить, кнопка «Записать»;
- ответ со ссылками на источники и страницы;
- под ответом коуча — кнопка «Прослушать ответ» (MP3 через `POST /api/tts`) и 👍/👎;
- вкладка «Программа»: текущий план и статусы запросов на изменение.

**Тренер:**
- «Очередь»: черновики изменений программ («было → станет», проверка Skill, кнопки «Принять / Поправить / Отклонить») и эскалации с ответом клиенту;
- «Клиенты»: профиль, заметка тренера, план, диалог клиента с коучем, запрос черновика от имени тренера;
- панель оценок: какие ответы коуча клиенты отметили 👍 и 👎;
- «История»: принятые, отклонённые и закрытые запросы.

| Вход | Ответ с цитатами ВОЗ | Эскалация боли тренеру |
|---|---|---|
| ![Вход](https://raw.githubusercontent.com/DevLuigiGit/tulpar-ai-coach/main/docs/screenshots/01-login.png) | ![Ответ с цитатами](https://raw.githubusercontent.com/DevLuigiGit/tulpar-ai-coach/main/docs/screenshots/03-answer-with-citations.png) | ![Эскалация](https://raw.githubusercontent.com/DevLuigiGit/tulpar-ai-coach/main/docs/screenshots/04-escalation.png) |

| Очередь тренера | Карточка клиента | Изменение применено |
|---|---|---|
| ![Очередь](https://raw.githubusercontent.com/DevLuigiGit/tulpar-ai-coach/main/docs/screenshots/05-trainer-queue.png) | ![Клиент](https://raw.githubusercontent.com/DevLuigiGit/tulpar-ai-coach/main/docs/screenshots/06-client-detail.png) | ![Применено](https://raw.githubusercontent.com/DevLuigiGit/tulpar-ai-coach/main/docs/screenshots/07-applied.png) |

## Telegram-бот

[@TulparFitnessBot](https://t.me/TulparFitnessBot), код — [`tulpar_ai/bot/bot.py`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/tulpar_ai/bot/bot.py). Бот проекта со своим токеном, не бот Tulpar. Запущен в том же процессе, что и API.

**Клиент:**
- текст, фото еды и голосовые идут в граф диалога;
- у карточки еды — кнопка «Записать в дневник»;
- под ответом из базы знаний — 👍/👎; после 👎 бот просит ответить комментарием «что не так» (можно и не отвечать);
- **на голосовое бот отвечает текстом и голосом**: сначала приходит текст, потом голосовое, пока пользователь уже читает. Для текста на казахском голос выбирается автоматически.

**Тренер** (его Telegram ID указан в `TRAINER_TELEGRAM_IDS`):
- получает черновики с «было → станет» и предупреждениями Skill, кнопки «Принять / Отклонить / Поправить»; «Поправить» ждёт комментарий одним сообщением и отправляет черновик на доработку;
- получает эскалации с причиной, кнопки «Ответить» и «Закрыть»;
- `/queue` — очередь целиком.

Это то же решение тренера, что в веб-очереди: принять можно одним нажатием с телефона.

**Ограничение:** токен бота может опрашивать только один процесс. Бот работает на Railway; в Docker Compose он выключен намеренно.

## Telegram Mini App

Бот открывает то же веб-приложение внутри Telegram:
- **кнопка меню «Открыть»** в чате с ботом;
- **кнопка «Открыть приложение»** под `/start` (только в личном чате — Telegram разрешает web_app-кнопки только там).

Вход без экрана логина: [`web/src/telegram.ts`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/web/src/telegram.ts) отправляет `WebApp.initData` в `POST /api/auth/telegram`, сервис проверяет подпись и выдаёт токен того же аккаунта, что и в чате с ботом. Если в браузере уже есть свежий токен этого же пользователя Telegram, он переиспользуется. Приложение разворачивается на весь экран, красит рамку в цвет темы и отключает сворачивание свайпом по ленте чата; «Выйти» закрывает Mini App.

```mermaid
sequenceDiagram
  participant U as Пользователь
  participant TG as Telegram
  participant W as Веб-приложение
  participant S as Сервис
  U->>TG: кнопка «Открыть»
  TG->>W: страница + WebApp.initData
  W->>S: POST /api/auth/telegram {init_data}
  S->>S: HMAC-SHA256 по токену бота, свежесть, формат хеша
  S-->>W: токен клиента или тренера
  W-->>U: чат или очередь без экрана входа
```

Как проверяется подпись и срок действия `initData` — на странице [Безопасность](Безопасность#доступ). Telegram принимает только https-адреса, поэтому локально без `WEBAPP_URL` кнопок нет; на Railway адрес берётся из `RAILWAY_PUBLIC_DOMAIN`.

## Оценки ответов 👍/👎

```mermaid
flowchart LR
  V["👍/👎 в вебе или в боте"] --> DB[("SQLite сервиса:<br/>одна оценка на ответ")]
  DB --> LS["LangSmith: feedback user_rating<br/>к трейсу этого хода"]
  DB --> TP["панель оценок тренера"]
  DB --> EX["tools/export_feedback.py:<br/>👎 → golden-кандидаты"]
```

- Оценка сначала сохраняется локально — это источник правды для тренера и выгрузки. Копия в LangSmith уходит в фоне: если LangSmith медленный или недоступен, голос всё равно сохранён.
- Одновременные нажатия (две вкладки, бот и веб) не создают дублей: «первый ли голос» решает сама вставка `INSERT … ON CONFLICT DO NOTHING`, а копии в LangSmith уходят в том же порядке, в каком голоса записаны.
- Id оценки в LangSmith привязан к трейсу хода, поэтому изменённый голос обновляет ту же оценку, а не добавляет вторую.
- Код: [`tulpar_ai/feedback.py`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/tulpar_ai/feedback.py), [`tests/test_feedback.py`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/tests/test_feedback.py).

## Голосовые ответы

Озвучка — edge-tts, голос `ru-RU-SvetlanaNeural`, для казахского текста `kk-KZ-AigulNeural`, MP3 24 кГц 48 кбит/с. Из текста перед озвучкой убираются цитаты `[n]`, разметка и дисклеймер, «ккал» и «г» читаются словами, длинный ответ обрезается по границе предложения на 600 символах с фразой «Остальное — в текстовом ответе». Замер на 20 вызовах: медиана синтеза 1,7 с, p95 7,0 с, медианный ответ — 13,3 с звучания ([`tts.json`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/evals/results/tts.json)). Выключается `TTS_ENABLED=false`.
