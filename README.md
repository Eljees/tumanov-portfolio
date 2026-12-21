# tumanov-portfolio

Реестр публикаций, выступлений и поданных заявок Юрия Туманова (Эльария / Psycho Drake).
Registry of publications, talks and conference submissions.

Репозиторий содержит **только метаданные и тексты** — исходные файлы (PDF, PPTX, DOCX, сканы) остаются
в Google Drive: `G:\My Drive\AI_Research\`.


## Где ещё

- Сайт-портфолио — **https://eljees.github.io** · [中文](https://eljees.github.io/?lang=zh) (исходник: [eljees.github.io](https://github.com/Eljees/eljees.github.io))
- Google Scholar — **https://scholar.google.com/citations?user=iH0LwcAAAAAJ**
- LinkedIn — https://www.linkedin.com/in/yury-tumanov-bb55b531/
- [Telegram · @psychodrake](https://t.me/psychodrake) · [WeChat · el'Aria (QR)](https://eljees.github.io/assets/contacts/wechat.png) · WeChat ID `wxid_r58tngr3n41322`
- Sessionize — https://sessionize.com/yury-tumanov/ (профиль спикера и история выступлений)
- Открытый код — https://github.com/search?q=is%3Apr+author%3AEljees+-user%3AEljees&type=pullrequests

## Что где

| Файл | Назначение |
|---|---|
| [`portfolio.md`](portfolio.md) | Готовый двуязычный документ портфолио — то же, что лежит в Drive как `.docx` |
| [`profile.yaml`](profile.yaml) | Профиль автора, направления, стек |
| [`talks.yaml`](talks.yaml) | Выступления, 2009 → 2026 |
| [`publications.yaml`](publications.yaml) | Статьи в журналах и медиа |
| [`submissions.yaml`](submissions.yaml) | Заявки CFP и статьи на рецензии, 2026 |
| [`press.yaml`](press.yaml) | Публикации других авторов о работе |
| [`oss.yaml`](oss.yaml) | Вклад в открытый код: публичные PR, коммиты, пуши и список проектов |

## Словарь статусов

**Выступления** — `delivered` состоялось · `confirmed` участие подтверждено, но ещё не состоялось ·
`participation` участие в мероприятии без подтверждённого доклада · `to_verify` требует уточнения.

**Публикации** — `published` вышло · `in_press` принято, в печати · `commissioned` тема согласована
с редакцией, текст пишется · `draft` готовый черновик · `to_verify` требует уточнения.

**Заявки** — `accepted` принято · `rejected` отказ · `awaiting_decision` решения пока нет ·
`submitted` подано · `prepared` пакет готов к подаче · `postponed` мероприятие перенесено ·
`not_submitted` материал готов, но заявка не подавалась.

## Что требует уточнения

- ZeroNights 2026 — решение по заявке от 06.06.2026.

## Границы

В репозиторий намеренно **не** попадают: персональные данные (паспорт, ИНН, СНИЛС, адрес, дата рождения),
внутренние имена систем, URL внутренних репозиториев, реальные метрики продуктивной среды и любые
непубличные артефакты работодателя. Всё содержимое пригодно для показа рецензенту или рекрутёру как есть.

## Как обновлять

1. Правим YAML-файлы — они источник истины.
2. Синхронизируем `portfolio.md`.
3. Экспорт в `.docx` для Google Docs:
   ```bash
   pandoc portfolio.md -o "Портфолио — публикации и выступления.docx"
   ```
