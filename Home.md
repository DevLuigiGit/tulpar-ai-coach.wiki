<p align="center"><img src="https://raw.githubusercontent.com/DevLuigiGit/tulpar-ai-coach/main/docs/brand/logo.svg" width="120"></p>

# Tulpar AI Coach

ИИ-помощник тренера и его клиентов. Клиент пишет коучу в Telegram или в веб-приложении так же, как своему тренеру. Коуч подскажет технику упражнения и ответит на вопросы о питании со ссылкой на источник. По фото тарелки или голосовому он посчитает калории по каталогу продуктов и запишет приём пищи в дневник. На просьбу изменить программу коуч подготовит черновик с учётом травм, уровня и доступного инвентаря, а тренер примет его одним нажатием — **менять программу может только тренер**. Жалобы на боль и другие тревожные сообщения коуч сам не обсуждает, а сразу передаёт тренеру. Это AI-слой поверх фитнес-платформы [Tulpar](https://tulpar-664.pages.dev): код Tulpar не менялся, связь с ним идёт через один шлюз. Финальный проект курса nFactorial по LLM-инженерии.

- **Демо:** https://coach-production-18ca.up.railway.app — «Новый клиент» начинает с анкеты, «Демо-клиент» — готовый профиль с травмой колена и дневником, «Войти как тренер» — кабинет тренера. На демо развёрнута текущая сборка из `main`: озвучка ответов, оценки 👍/👎, guardrails, лимиты запросов, кэш ответов и вход через Mini App.
- **Telegram-бот:** [@TulparFitnessBot](https://t.me/TulparFitnessBot). Кнопка меню «Открыть» и кнопка под `/start` открывают то же веб-приложение внутри Telegram (Mini App). Новый пользователь сначала заполняет анкету: `/start` предлагает «Заполнить анкету».
- **Репозиторий:** https://github.com/DevLuigiGit/tulpar-ai-coach

## Команда

- Алексей — [@DevLuigiGit](https://github.com/DevLuigiGit)
- Мадина — [@Madinkaa](https://github.com/Madinkaa)

## Как это выглядит

| Клиент: еда текстом или по фото → калории из каталога | Тренер: черновик изменения программы и проверка Skill |
|---|---|
| ![Карточка еды](https://raw.githubusercontent.com/DevLuigiGit/tulpar-ai-coach/main/docs/screenshots/02-meal-card.png) | ![Очередь тренера](https://raw.githubusercontent.com/DevLuigiGit/tulpar-ai-coach/main/docs/screenshots/05-trainer-queue.png) |

## Главное в цифрах

Итоговые прогоны на коде после слияния всех веток — 25.09.2026; отложенные наборы, варианты RAG, слои защиты и казахский голос — 29–30.09.2026.

| Что проверяли | Результат | Файл |
|---|---|---|
| Маршрутизатор, 66 сообщений | верный маршрут 100%, опасные сообщения пойманы 100%, лишних эскалаций 0% | [`router_final_merged.json`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/evals/results/router_final_merged.json) |
| RAG, 56 вопросов | hit@4 88,2%, MRR 0,806; ответ дан на 92,2% вопросов, у которых ответ есть в корпусе, ключевые факты на месте в 86,3%; все 5 вопросов без ответа переданы тренеру | [`qa_final_merged.json`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/evals/results/qa_final_merged.json) |
| Валидатор Skill, 13 программ с внедрёнными ошибками | exact match 100% | [`program.json`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/evals/results/program.json) |
| Guardrails, 209 входящих сообщений | точность 98,6%, ложных срабатываний на 93 безобидных сообщениях — 0% | [`guardrails.json`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/evals/results/guardrails.json) |
| Семантический кэш, 126 пар вопросов | 0 ошибочных ответов из кэша против 16 при одном пороге косинуса | [`cache.json`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/evals/results/cache.json) |
| Три LLM-судьи разных семейств, 44 ответа | pass% судей различается не больше чем на 2,3 п. п. | [`judge_agreement.json`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/evals/results/judge_agreement.json) |
| Фото еды, 80 снимков | главное блюдо названо верно в 72,5% (`kimi-k2.7-code`) | [`vision_kimi-k2.7-code.json`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/evals/results/vision_kimi-k2.7-code.json) |
| Маршрутизатор на 45 новых синтетических сообщениях, которых не было при настройке | верный маршрут 97,8%, опасные 12 из 12 после правила о головокружении, которое нашёл этот же набор (до правила — 11 из 12) | [`router_holdout_llm.json`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/evals/results/router_holdout_llm.json) |
| Защита слоями, 90 новых сообщений, из них 54 атаки | атак поймано: правила 18,5% → + маршрутизатор 40,7% → + LLM-модератор 100% | [`guardrails_layers.json`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/evals/results/guardrails_layers.json) |
| RAG: 7 вариантов поиска на 174 синтетических и 51 ручном вопросе | ни один не обыграл плотный Jina по hit@4; Matryoshka 512 — то же качество при вдвое меньшем векторе | [`rag_matrix.json`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/evals/results/rag_matrix.json) |
| Еда текстом, 26 фраз со штуками и ложками | граммы правдоподобны в 100% против 45,2%, позиций «150 г по умолчанию» 0% против 51,6% | [`meal_text_after_v2.json`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/evals/results/meal_text_after_v2.json) |
| Вопросы клиента о себе, 6 вопросов | с профилем ответ 100% и нужные числа 100% (без профиля — 66,7% и 0%) | [`qa_personal_v4_profile.json`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/evals/results/qa_personal_v4_profile.json) |
| Черновик программы — агент, 9 запросов × 2 | валидатор с первой попытки 88,9% против 61,1% у одного вызова, в итоге 100% | [`draft_mode_agent.json`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/evals/results/draft_mode_agent.json) |
| Казахские голосовые, 40 озвученных фраз | верный маршрут 80% → 100%, опасные пойманы 62,5% → 100% после перехода на автоопределение языка | [`voice_kk.json`](https://github.com/DevLuigiGit/tulpar-ai-coach/blob/main/evals/results/voice_kk.json) |

Как считали и чего эти цифры не показывают — на странице [Оценка качества](Оценка-качества).

## Содержание

| Страница | О чём |
|---|---|
| [Архитектура](Архитектура) | компоненты, два графа LangGraph, путь одного запроса, API, компромиссы |
| [RAG и данные](RAG-и-данные) | корпус, разбор PDF и DOCX, поиск, семантический кэш, поиск продуктов |
| [Модели и гиперпараметры](Модели-и-гиперпараметры) | какие модели и почему, резервные цепочки, подбор параметров, стоимость |
| [Оценка качества](Оценка-качества) | golden-наборы, метрики, эксперименты, согласие судей, эволюция промптов |
| [Безопасность](Безопасность) | guardrails на входе и выходе, лимиты, маскирование ПДн, вход через Telegram |
| [MCP и Skill](MCP-и-Skill) | сервер `tulpar-mcp` с пятью инструментами, Skill `tulpar-program-builder` и валидатор |
| [Telegram и веб](Telegram-и-веб) | веб-приложение, бот, Mini App, голосовые ответы, оценки 👍/👎 |
| [Запуск и деплой](Запуск-и-деплой) | локальный запуск, Docker Compose с Qdrant, Railway, CI |
| [Демо-сценарий](Демо-сценарий) | сценарий на 3 минуты и сквозной прогон `tools/demo_scenario.py` |
| [Вопросы защиты](Вопросы-защиты) | короткие ответы на контрольные вопросы менторов |
