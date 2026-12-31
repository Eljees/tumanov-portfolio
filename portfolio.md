# Юрий Туманов — публикации и выступления
## Yuriy Tumanov — Publications and Talks

Актуально на 31.12.2026 · As of 2026-12-31

---

## Профиль · Profile

**Туманов Юрий Михайлович** (Эльария, Psycho Drake) — кандидат технических наук, ведущий эксперт по безопасной разработке и MLSecOps в ПАО «Ростелеком». Более 17 лет в информационной безопасности, application security и DevSecOps: построение процессов secure SDLC, внедрение SAST, DAST и SCA, управление уязвимостями, безопасность CI/CD и контейнерной инфраструктуры. Ранее развивал направление безопасной разработки в МТС, «СберТехе» и НТЦ ИТ РОСА. Преподавал дисциплины по информационной безопасности в НИЯУ МИФИ, выпускником которого является.

Текущая исследовательская линия — **ZeroFalse**: доказательный (evidence-first) триаж срабатываний статического анализа с помощью локальных языковых моделей. Модель не получает права на вердикт, пока не сошлётся на проверяемые улики в коде; при недостатке улик система честно отвечает `Unknown` и возвращает находку человеку. Стек экспериментов: Qwen2.5-Coder-14B-AWQ на vLLM, одна потребительская видеокарта с 16 ГБ VRAM.

> **Yuriy M. Tumanov** — Candidate of Technical Sciences, Lead Application Security expert at Rostelecom, in information security since 2001, MEPhI alumnus. Current research: evidence-anchored SAST triage with local LLMs inside a closed perimeter — a model may confirm a finding only when it cites verifiable evidence anchors, and must answer `Unknown` otherwise.

**LinkedIn:** https://www.linkedin.com/in/yury-tumanov-bb55b531/

**Sessionize:** https://sessionize.com/yury-tumanov/

[Telegram · @psychodrake](https://t.me/psychodrake) · [WeChat · el'Aria (QR)](https://eljees.github.io/assets/contacts/wechat.png) · WeChat ID `wxid_r58tngr3n41322`

**Направления · Focus areas**

| RU | EN |
|---|---|
| Evidence-first триаж SAST на локальных LLM | Evidence-anchored SAST triage with local LLMs |
| Снижение false positive в SAST / SCA / secret scanning без потери реальных находок | False-positive reduction without losing true findings |
| DevSecOps-автоматизация, качество правил анализаторов | DevSecOps automation, analyzer rule quality |
| Безопасность ИИ-агентов в закрытом контуре | Security controls for AI agents in restricted perimeters |
| Безопасность Kubernetes и контейнерной инфраструктуры | Kubernetes and container infrastructure security |

---

## Ключевые результаты · Headline results

- **746** срабатываний SAST, размеченных экспертами независимо от модели. Полное трёхклассовое совпадение — **47,5 %**; на 276 случаях, где содержательный вердикт вынесли и эксперт, и модель, — **80,8 %**; на пяти классах CWE, отобранных формальным правилом допуска, — **93,8 %** (150 из 160).
- **75 727** уникальных находок в ретроспективной выборке (нормализовано ~1,57 млн исторических записей): **precision 98,5 %**, recall 74,6 %, F1 0,85 для класса Confirmed при доле `Unknown` 9,6 %.
- Детерминированная дистилляция улик сокращает вход с **7 607** до **3 413** токенов, сохраняя совпадение 0,92 на решённых случаях.
- Формальное правило допуска класса дефектов к автоматизации: `D(c)=1`, если `n(c) ≥ 10`, `a(c) ≥ 0,75` и `m(c) ≥ 8`. Допуск прошли CWE-256, CWE-321, CWE-330, CWE-506, CWE-798.

---

## Открытый код · Open source

<!-- OSS-STATS -->
Число коммитов в публичных репозиториях, учтённых GitHub с момента создания аккаунта, — **644**. Число пушей в доступной истории публичных репозиториев Eljees, включая форки, — **619**.

На **31.12.2026** всего отправлено **1207** публичных PR в сторонние репозитории. Принято **371**, открыто **770**, закрыто без слияния **66**. Хотя бы один PR принят в **249** из **950** репозиториев.
<!-- /OSS-STATS -->

Патчи в инструменты статического анализа, SBOM-утилиты и сканеры безопасности: pylint, astroid, rubocop, PMD, SpotBugs, detekt, revive, NullAway, sqlfluff, isort, docformatter, flake8-bugbear, prospector, codespell, syft, grype, grype-db, scancode-toolkit, cve-bin-tool, DependencyCheck, kubescape, MobSF, OpenSCAP, conftest, sbomqs, sbomasm, cyclonedx-gomod, gcovr, kcov, slipcover, cargo-llvm-cov, go-test-coverage, diff_cover, scalac-scoverage-plugin, lizard, vale, markdownlint-cli, editorconfig-checker, language-docker, requirements-detector.

[Методика подсчёта](https://github.com/Eljees/eljees.github.io#github-activity) · [Данные и список проектов](oss.yaml)

## В фокусе медиа · In the media

**Внутренний портал Ростелекома · 16 декабря 2026 · Новости инфобеза**

[Эксперт ИБ выступил на конференции по компьютерным наукам и коммуникациям в Китае](https://eljees.github.io/#rt-portal-iccc-2026)

Сколько времени экономит языковая модель и сколько уязвимостей она пропускает? На IEEE ICCC в Чэнду Юрий Туманов предложил сравнить, как специалисты проверяют одни и те же предупреждения с подсказками ИИ и без них.

*Rostelecom internal portal · 16 December 2026 · Information security expert speaks at a conference on computers and communications in China*

*How much time does a language model save, and how many vulnerabilities does it miss? At IEEE ICCC in Chengdu, Yury Tumanov proposed comparing how specialists review the same alerts with and without AI assistance.*

[Доклад в Чэнду и видеозапись](https://eljees.github.io/#iccc-2026) · [Фото](https://eljees.github.io/assets/photos/press/iccc-2026-chengdu.jpg)

**Внутренний портал Ростелекома · 3 ноября 2026 · Новости инфобеза**

[Эксперт «Ростелекома» выступил на международной конференции CCCI 2026 в Китае](https://eljees.github.io/#rt-portal-ccci-2026)

Кто принимает окончательное решение — модель или человек? После доклада о ZeroFalse на IEEE CCCI Юрий Туманов ответил на вопрос из аудитории и объяснил, как проверить выводы ИИ по коду.

*Rostelecom internal portal · 3 November 2026 · Rostelecom expert speaks at the international CCCI 2026 conference in China*

*Who makes the final decision, the model or the human? After his ZeroFalse talk at IEEE CCCI, Yury Tumanov answered a question from the audience and explained why a reviewer needs to check the model’s reasoning against the code.*

[Доклад из Шанхая и материалы](https://eljees.github.io/#ccci-2026) · [Фото](https://eljees.github.io/assets/photos/press/ccci-2026-shanghai.jpg)

**Tproger · 18 сентября 2026 · Экспертный комментарий**

[«AI пишет, AI проверяет: почему уязвимости появляются пачками и как понять, какие из них настоящие»](https://tproger.ru/articles/ai-piwet-ai-proveryaet-pochemu-uyazvimosti-poyavlyayutsya-pachkami-i-k)

Автор статьи — Ислам Виндижев.

Юрий Туманов объясняет, как сверить вывод языковой модели с исходным кодом и когда передать предупреждение SAST на проверку специалисту.

*Yury Tumanov explains how to check a language model’s assessment against the source code and when a SAST alert needs human review.*

[Доклад на OFFZONE 2026](https://eljees.github.io/#offzone-2026)

---

## Выступления · Talks

### 2026

**IEEE ICCC 2026**, 12 декабря 2026, Чэнду, Китай — *Evidence-Anchored LLM Triage for Static Application Security Testing in CI/CD Pipelines*. Очный доклад IC012, Oral Session 2, зал Yuerong. На примере 746 предупреждений SAST разобраны расхождения между оценками языковой модели и эксперта и способы проверить выводы по коду или конфигурации.

*Presented in person in Chengdu on 12 December 2026. The talk compares model and expert decisions on 746 SAST alerts and shows how to check the evidence behind each verdict.*

[Видео на YouTube](https://www.youtube.com/watch?v=9fNWCXnYSmU) · [Слайды (PDF)](https://eljees.github.io/slides/ICCC_2026_IC012_Tumanov.pdf) · [Фотографии и ИИ-иллюстрации](https://eljees.github.io/#iccc-2026-gallery) · [Расписание конференции](https://www.iccc.org/program.html) · [Пост в LinkedIn](https://www.linkedin.com/posts/yury-tumanov-bb55b531_appsec-sast-share-7539064266088202241-cnza/)

**[КИБ-2026](https://eljees.github.io/#kib-2026-mephi)**, 3 декабря 2026, НИЯУ МИФИ, Москва — **«Метод доказательного триажа предупреждений статического анализа на основе проверки свойств и инвариантов безопасности с использованием локальных языковых моделей»**. Ю. М. Туманов, ПАО «Ростелеком». Очный доклад на секции № 4 «Безопасность разработки программного обеспечения», аудитория К-312.

*Presented in person at MEPhI in Moscow on 3 December 2026. A local language model extracts evidence from source code. A program verifies that evidence and applies a decision rule. Unresolved SAST alerts go to a specialist.*

[Видео на YouTube](https://www.youtube.com/watch?v=_ccl3NrUb_Q) · [Кадры и ИИ-иллюстрации](https://eljees.github.io/#kib-2026-mephi-gallery) · [Фотографии сборника](https://eljees.github.io/#kib-2026-books) · [Программа секции](https://kib.mephi.ru/assets/program/pr2026napr4.pdf) · [Тезисы](https://kib.mephi.ru/assets/program/Trudy_KIB-2026_tom2.pdf#page=17) · [Пост в LinkedIn](https://www.linkedin.com/posts/yury-tumanov-bb55b531_appsec-codereview-share-7539064525514387456-9R_e/)

**[День «Ростелекома» в ПГУТИ](https://eljees.github.io/#rostelecom-pguti-2026)**, 24 ноября 2026, Самара — **«ИИ в ИБ: всё есть яд и всё есть лекарство»** / *AI in information security: everything is poison, everything is medicine*. В завершение образовательного трека Юрий Туманов показал, как ZeroFalse проверяет выводы локальной модели по коду. В эксперименте удалось автоматически разобрать 55,5 % из 2 546 предупреждений статического анализатора.

[Полная запись на YouTube](https://www.youtube.com/watch?v=VQJUQZAnpt8) · [Слайды (PDF)](https://eljees.github.io/slides/Tumanov_AI_IB_PGUTI_2026.pdf) · [Кадры и ИИ-иллюстрации](https://eljees.github.io/#rostelecom-pguti-2026-gallery) · [Пост в LinkedIn](https://www.linkedin.com/posts/yury-tumanov-bb55b531_appsec-localllms-share-7539064595915874304-iuVH/)

[Ролик «Ростелекома» (17 с)](https://t.me/rostelecom_molodezh/947) · [Фото сцены, стоп-кадры (00:06 и 00:12) и две ИИ-иллюстрации по ним в стиле киберпанк](https://eljees.github.io/#pguti-2026-rostelecom) · [Оригинал фото ПГУТИ](https://disk.yandex.ru/d/JlTYLB4WYQVu4Q/IMG_8456.JPG) · [Публикация «Ростелекома» о докладе Юрия Туманова](https://t.me/rostelecom_molodezh/948) · [Итоги мероприятия](https://www.company.rt.ru/press/REGIONALNEWS/d480654/)

**IEEE CCCI 2026**, 17 октября 2026, Шанхай, Китай — *Evidence-Gated SAST Triage with Small Local LLMs: A ZeroFalse-Inspired Precision-First Pipeline*. Доклад по видеосвязи из Шанхая, секция **Cybersecurity 1** (14:45–16:00 по времени Китая). Конференция: 16–18 октября; полное название — International Conference on Communications, Computing, Cybersecurity, and Informatics.
Сертификат онлайн-участия: https://eljees.github.io/assets/certificates/ccci-2026-attendance-tumanov.pdf · [Архив официальной программы, с. 16](https://web.archive.org/web/20261115221818id_/https://ccci.udg.edu/CCCI2026_program_brochure_v2.pdf#page=16) · Материалы: https://eljees.github.io/#ccci-2026 · [Пост в LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7543586657028173824/)

*Presented by video link from Shanghai on 17 October 2026, Cybersecurity 1. Certificate of online attendance issued by IEEE CCCI 2026. [Conference paper](https://doi.org/10.1109/CCCI70434.2026.11835201) added to IEEE Xplore on 22 December 2026.*

**ISCRA Talks 2026** (19 сентября 2026, Конгресс-холл МГТУ им. Н. Э. Баумана, Москва), зал «Квант», 16:45–17:30 — **«Не все дефекты одинаковы: как структура SAST-находки ломает LLM-триаж»** / *Not all defects are alike: how the structure of a SAST finding breaks LLM triage*. Срабатывания SAST делятся на два типа по форме доказательства: **property** — нарушение факта в одной точке кода (например, пароль в исходнике), **trace** — путь данных от источника ко входу опасной операции. Эксперимент на 38 классах дефектов: один универсальный вопрос «покажи путь атаки» похоронил 140 из 363 реальных уязвимостей — «похоронил» значит закрыл реальную уязвимость как ложное срабатывание. В докладе — роутер (маршрутизатор) по структуре доказательства, семь подтипов property-сработок P0–P6, evidence-gate (правило «перечисли факты до вердикта») и экзамен против 2 546 решений людей.
Программа конференции: https://iscra-talks.ru/#tracks · Презентация: https://eljees.github.io/slides/Tumanov_ZeroFalse_ISCRA_2026.pdf · [Фотографии выступления](https://eljees.github.io/#talk-photos) · фото @romanpnn · [Пост в LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7544311430481719296/)

**ёPRSTCON 2026** (май 2026, трек locB «Магистраль») — **«От мешка false positive до нормального вердикта: паяем ZeroFalse-inspired LLM-триаж на локальных моделях»**. Видео, слайды и транскрипт: https://www.yoprstcon.ru/articles_manual_locB_html/11-zerofalse-llm-triage.html

**OFFZONE 2026** (20–21 августа 2026, Москва), трек **AppSec.Zone** — **«ZeroFalse для SAST: локальные LLM, evidence-gate и триаж без галлюцинаций»** / *ZeroFalse for SAST: local LLMs, evidence gating and triage without hallucinated verdicts*. Заявка подана 27 апреля, принята CFP-комитетом 14 июля.
Страница доклада: https://offzone.moscow/program/zerofalse-for-sast-local-llms-evidence-gating-and-triage-without-hallucinated-verdicts/
Видео: [YouTube](https://www.youtube.com/watch?v=1-k3_9xWoNc) · [VK Видео](https://vkvideo.ru/video-172362100_456239390) · Презентация: https://eljees.github.io/slides/Tumanov_ZeroFalse_OFFZONE_2026.pdf · копия на сайте конференции: https://offzone.moscow/upload/iblock/b9f/4dpabonhkb2shd94u1amvqpxpqk2vgkm/AppSec_Zone_Tumanov_%D0%9EFFZONE2026.pdf

**STF Talks** (2026) — участие подтверждено официальным письмом организаторов.

### 2024

**Positive Hack Days 2024** — запись выступления: https://vk.com/video-28022322_456240844

### 2022

**OSday**, 24 июня 2022 — запись трансляции, выступление с 7:26:14: https://youtu.be/IZNjxJoBg-c?t=26774

### 2012 и ранее

**[Microsoft 2012 Summer School on Concurrency](https://eljees.github.io/#msr-concurrency-2012)**, Санкт-Петербург, 22–29 августа 2012 — участник летней школы Microsoft Research и НИУ ИТМО по параллельному программированию.
Тема заявки — выявление вредоносного кода в облачных средах с помощью графов потока управления и сигнатур.
[Диплом участника (PDF)](https://eljees.github.io/assets/certificates/microsoft-concurrency-2012-tumanov.pdf) · [Слайды преподавателей](https://homes.cs.washington.edu/~djg/msr_russia2012/) · [Отчёт Microsoft Research](https://www.microsoft.com/en-us/research/blog/concurrency-and-parallelism-in-the-venice-of-the-north/) · [Анонс на Хабре](https://habr.com/ru/companies/microsoft/articles/138095/)

**Защита кандидатской диссертации**, 28 мая 2012, диссертационный совет ДМ 212.130.08 при НИЯУ МИФИ — запись: https://vk.com/video196891_167335441

**[Microsoft Research Summer School 2011](https://eljees.github.io/#msr-summer-school-2011)**, Кембридж, Великобритания, 27 июня — 1 июля 2011 — стендовый доклад *Behavioral detection of malicious interpreted code*.
Юрий Туманов, НИЯУ МИФИ. Выявление вредоносного поведения в JavaScript по графу потока управления программы и поведенческим сигнатурам.
[Постер (PDF, A1)](https://eljees.github.io/slides/Tumanov_MSR_Cambridge_2011_Poster.pdf) · [Программа школы](https://www.microsoft.com/en-us/research/event/phd-summer-school-2011/agenda/) · [Отчёт Microsoft с общей фотографией](https://www.microsoft.com/en-us/research/blog/top-students-descend-on-microsoft-research-cambridge/)

**[«УМНИК-Сколковец»](https://eljees.github.io/#skolkovo-umnik-2011)**, Центр международной торговли, Москва, 15 марта 2011 — победитель конкурса «Кадровый резерв молодых учёных и специалистов „Сколково“».
Проект «Система детектирования вредоносного интерпретируемого кода на основе поведенческого анализа».
[Презентация (PDF, 9 слайдов)](https://eljees.github.io/slides/Tumanov_UMNIK_Skolkovo_2011.pdf) · [Пресс-релиз фонда «Сколково» о суперфинале](https://dochub.sk.ru/news/b/pressreleases/archive/2011/03/16/sostoyalsya-pervyy-superfinal-umnikskolkovec.aspx)

**Конкурс молодёжных предпринимательских проектов «Своё дело»**, Москва, 18 мая 2011 — защита проекта, заявка от НИЯУ МИФИ.

**X конкурс молодёжных инновационных проектов технопарка МИФИ**, Москва, 2011.

**XIV международная телекоммуникационная конференция молодых учёных и студентов «Молодёжь и наука»**, Москва, 2011.

**Научная сессия НИЯУ МИФИ-2011** — «Выявление интерпретируемого вредоносного кода на основе поведенческих сигнатур». В программе сессии доклад заявлен как «Поведенческий анализ вредоносного кода, реализованного на языке JavaScript» / *Behaviour analysis of JavaScript malicious code*. Аннотация опубликована в сборнике (Т. 3, с. 165).

**7-я Курчатовская молодёжная научная школа**, РНЦ «Курчатовский институт», Москва, 10–12 ноября 2009 — «Использование поведенческого анализа для выявления вредоносного кода, на примере JavaScript сценариев»; доклад, презентация, аннотация в сборнике (с. 157).

**РусКрипто'2009** — «Разработка программы обнаружения вредоносных сценариев JavaScript на основе поведенческих сигнатур»: http://www.ruscrypto.org/sources/conference/rc2009/

**XI Национальный форум информационной безопасности «Информационная безопасность России в условиях глобального информационного общества» (Инфофорум)**, Москва, 29–30 января 2009: http://www.infoforum.ru/news/?p=628&n=819

Список выступлений 2009–2011 годов сверен с разделом «Публикация и апробация работы» автореферата диссертации.

---

## Публикации · Publications

### 2026

**[Evidence-Gated SAST Triage with Small Local LLMs: A ZeroFalse-Inspired Precision-First Pipeline](https://ieeexplore.ieee.org/document/11835201)** — Y. M. Tumanov // 2026 International Conference on Communications, Computing, Cybersecurity, and Informatics (CCCI), Shanghai, China, 16–18 October 2026. IEEE, pp. 1–7. DOI [10.1109/CCCI70434.2026.11835201](https://doi.org/10.1109/CCCI70434.2026.11835201).

**[«Метод доказательного триажа предупреждений статического анализа на основе проверки свойств и инвариантов безопасности с использованием локальных языковых моделей»](https://eljees.github.io/#kib-2026-paper)** — Туманов Ю. М. // Кибернетика и информационная безопасность (КИБ-2026). Сборник научных трудов в 3 т. М. — НИЯУ МИФИ, 2026. Т. 2. С. 16–17. ISBN 978-5-7262-3309-3 (т. 2). [Тезисы в сборнике МИФИ (PDF)](https://kib.mephi.ru/assets/program/Trudy_KIB-2026_tom2.pdf#page=17).

**«Искусственный интеллект в арсенале нарушителя: анализ новых вызовов информационной безопасности»** — Коркин И. Ю., Туманов Ю. М., Докучаева О. Н. // «Вопросы кибербезопасности», 2026, № 4 (74), с. 64–70 (ВАК, РИНЦ). DOI: 10.21681/2311-3456-2026-4-64-70. [PDF издателя](https://cyberrus.info/wp-content/uploads/2026/09/%D0%92%D0%9A-4-2026_4_%D0%A1%D0%B1%D0%BE%D1%80%D0%BA%D0%B0-2_%D0%BB%D0%B5%D0%B3%D0%BA%D0%B8%D0%B9_7_%D0%9A%D0%BE%D1%80%D0%BA%D0%B8%D0%BD.pdf) · номер: https://cyberrus.info/№-4-74/ Путь статьи: заявка 1 апреля → заключение о возможности открытой публикации и антиплагиат → финальный пакет 7 мая → вычитка 9 августа → вёрстка 18 августа → тиражирование 21–25 августа 2026.

**"Weaponizing Intelligence: AI in the Hacker's Arsenal"** — Igor Korkin, Yuriy Tumanov, Oksana Dokuchaeva // eForensics Magazine, Vol. 13 No. 04 «AI in Forensics: The Age of Autonomy», pp. 26–39. [Номер журнала](https://eforensicsmag.com/download/ai-in-forensics-the-age-of-autonomy-2/). Как генеративный ИИ меняет экономику киберпреступности и какую поверхность атаки создают LLM-приложения: prompt injection, отравление данных для retrieval, раскрытие чувствительной информации, небезопасная обработка вывода, избыточные полномочия агента и злоупотребление доверенным ИИ-ассистентом через скомпрометированную сессию пользователя. Риски переведены в оборонительный процесс — авторизованное тестирование, сбор доказательств, инженерные исправления — с опорой на MITRE ATLAS и OWASP LLM Top 10.

**«Тесное окно: промпт-инжиниринг для локального триажа уязвимостей на одной видеокарте»** — журнал «Хакер», рубрика «Кодинг». Тема согласована с редакцией 24 июня 2026, статья в работе; готовы карточка статьи и несколько редакций текста.

**«Звезда в машинном тумане: как ИИ стал оружием, целью и чужим голосом в браузере»** — Ю. М. Туманов («Ростелеком»), И. Ю. Коркин (Positive Technologies), О. Н. Докучаева (ФМБА России) // Хабр, корпоративный блог «Ростелекома», 30 июля 2026. https://habr.com/ru/companies/rostelecom/articles/1064994/ — пять ролей ИИ-ассистента в безопасности: ускоритель атаки, доверенный интерфейс, мишень для prompt injection, щит и шлюз к чувствительным данным.

**«False positive под небом цвета телевизора, настроенного на мертвый канал»** — Ю. М. Туманов (psycho_drake) // Хабр, корпоративный блог «Ростелекома», 16 июля 2026. https://habr.com/ru/companies/rostelecom/articles/1059670/ — разбор локального LLM-триажа SAST: Qwen2.5-Coder-14B на RTX 4080, evidence packages, строгая JSON-схема, post-валидация, 746 размеченных вручную находок.

### Диссертация

**«Защита сред облачных вычислений путём верификации программного обеспечения на наличие деструктивных свойств»** — диссертация на соискание учёной степени кандидата технических наук, специальность 05.13.19 «Методы и системы защиты информации, информационная безопасность». НИЯУ МИФИ, 2012; 135 страниц, 106 наименований литературы. Защита 28 мая 2012 в диссертационном совете ДМ 212.130.08.

Научный руководитель — А. Н. Велигура, к.ф.-м.н., доцент кафедры № 42 «Криптология и дискретная математика». Официальные оппоненты — В. И. Королёв, д.т.н., ведущий научный сотрудник ИПИ РАН, и П. В. Смирнов, к.т.н., ООО «КРИПТО-ПРО». Ведущая организация — ФГУП «ВНИИПВТИ».

Внедрения: Центр вирусных исследований и аналитики ESET (формальный вывод о наличии деструктивных свойств в анализируемых образцах ПО); ООО «Связьмонтажкомплектация» (тестирование ПО для облачных сред); ООО «ТСС» (модели описания ПО и деструктивного свойства, оценка вероятностей ошибок первого и второго рода при оценке рисков); НИЯУ МИФИ — две лабораторные работы курса «Языки программирования 2».

По теме диссертации — 11 публикаций, 7 из них в изданиях перечня ВАК.

### 2009–2015 — журнал «Безопасность информационных технологий» (БИТ), НИЯУ МИФИ

**Том 22, № 3, 2015** — «Разработка комплексных регрессионных функциональных и нагрузочных тестов». А. А. Краснопевцев, А. В. Мамаев, Ю. М. Туманов.

**Том 22, № 1, 2015** — «Разработка типовых решений для автоматизации функционального и нагрузочного тестирования». А. А. Краснопевцев, А. В. Мамаев, Ю. М. Туманов.

**Том 19, № 3, 2013, с. 54–57** — «Модель программного обеспечения, выполняемого на средстве вычислительной техники, входящем в состав грид-сети». Т. А. Митюшкина, Ю. М. Туманов.

**Том 19, № 3, 2013, с. 31–34** — «Модель сервера облачных вычислений, реализуемых на грид-сети». К. В. Карман, Ю. М. Туманов.

**Том 20, № 1, 2013, с. 63–65** — «Применение искусственной иммунной системы для защиты среды распределённых вычислений». А. А. Краснопевцев, Ю. М. Туманов.

**№ 4, 2011, с. 103–105** — «Защита среды распределенных вычислений при помощи искусственных иммунных систем». А. В. Моисеев, А. А. Станкевичус, Ю. М. Туманов. Выполнено в ходе НИР «Применение искусственной иммунной системы для защиты среды распределенных вычислений», госконтракт № П1314, ФЦП «Научные и научно-педагогические кадры инновационной России» на 2009–2013 годы.

**№ 1, 2011, с. 82–83** — «О реализации метода полного опробования ключей криптосистем в условиях различных математических распределённых вычислений». А. А. Варфоломеев, А. М. Коренева, А. А. Краснопевцев, Ю. М. Туманов, В. М. Фомичев.

**№ 2, 2010, с. 83–86** — «Поиск уязвимостей по бинарному коду с помощью проверки выполнимости ограничений» / *Vulnerability detection in binary code based on constraint satisfiability checking*. А. В. Филоненко, И. К. Исаев, Д. В. Сидоров, Ю. М. Туманов. Тестирование на основе моделей, инструмент Avalanche поверх Valgrind и решателя STP.

**№ 1, 2010, с. 115–117** — «Использование поведенческого анализа с применением поведенческих сигнатур для выявления вредоносного кода на примере JavaScript-сценариев». С. В. Гаврилюк, Ю. М. Туманов. https://bit.mephi.ru/index.php/bit/article/view/791

**№ 1, 2010, с. 53–54** — «Разработка метода защиты вычислительных Грид-сетей от намеренного искажения результата вычислений». С. В. Гаврилюк, Ю. М. Туманов.

**№ 4, 2009, с. 63–65** — «Обнаружение вредоносных сценариев JavaScript на основе поведенческих сигнатур». Ю. М. Туманов.

### Прочие издания 2009–2011

**НИЯУ МИФИ, 2011** — «История развития воздушных параметрических антенн и возможность их применения в задачах защиты информации». А. А. Варфоломеев, А. М. Коренева, А. А. Краснопевцев, Ю. М. Туманов и др. Выходные данные уточняются; запись индексирована Google Scholar.

**«Бизнес и Безопасность в России», июнь 2009, с. 130–131** — «Разработка системы обнаружения вредоносных сценариев JavaScript на основе поведенческих сигнатур». А. А. Станкевичус, Ю. М. Туманов.

### Сборники конференций

**Научная сессия НИЯУ МИФИ-2011. Аннотации докладов. Т. 3.** — М.: НИЯУ МИФИ, 2010, с. 165. ISBN 978-5-7262-1385-9 — «Выявление интерпретируемого вредоносного кода на основе поведенческих сигнатур».

**Yury Tumanov. [Behavioral detection of malicious interpreted code](https://eljees.github.io/slides/Tumanov_MSR_Cambridge_2011_Poster.pdf)**. Стендовый доклад, [Microsoft Research Summer School 2011](https://www.microsoft.com/en-us/research/event/phd-summer-school-2011/), Кембридж. [Библиографическая запись в автореферате, с. 19, п. 9](https://lib-repository.mephi.ru/abstracts_of_dissertations_mephi/Tumanov_Zaschita_sred_oblachnyh_vychislenij_putem_verifikacii_2012.pdf#page=19).

**Сборник аннотаций работ 7-й Курчатовской молодёжной научной школы**, РНЦ «Курчатовский институт», 10–12 ноября 2009, Москва, с. 157 — «Использование поведенческого анализа для выявления вредоносного кода, на примере JavaScript сценариев». НИЯУ МИФИ, кафедра «Криптология и дискретная математика».

**«РусКрипто'2009»** — «Разработка программы обнаружения вредоносных сценариев JavaScript на основе поведенческих сигнатур»: http://www.ruscrypto.org/sources/conference/rc2009/

---

## Заявки и подачи 2026 · Submission pipeline 2026

Базовый срез заявок — 8 сентября 2026 года. Данные ICCC 2026 и КИБ-2026 сверены 16 декабря, данные CCCI 2026 обновлены 23 декабря 2026 года.

### Принято

| Площадка · Venue | Работа · Work | Решение |
|---|---|---|
| **IEEE ICCC 2026**, Чэнду, 11–14.12.2026 | *Evidence-Anchored LLM Triage for Static Application Security Testing in CI/CD Pipelines* (IC012) | Принято. [Очный доклад состоялся 12 декабря](https://eljees.github.io/#iccc-2026) |
| **КИБ-2026**, НИЯУ МИФИ, Москва, 2–3.12.2026 | «Метод доказательного триажа предупреждений статического анализа на основе проверки свойств и инвариантов безопасности с использованием локальных языковых моделей» | [Очный доклад состоялся 3 декабря](https://eljees.github.io/#kib-2026-mephi). [Тезисы опубликованы](https://kib.mephi.ru/assets/program/Trudy_KIB-2026_tom2.pdf#page=17) |
| **CCCI 2026** | *Evidence-Gated SAST Triage with Small Local LLMs: A ZeroFalse-Inspired Precision-First Pipeline* (EDAS #1571283070) | **Принято 4 сентября 2026 года. Доклад состоялся 17 октября по видеосвязи из Шанхая.** Сертификат участия опубликован. 22 декабря [статья появилась в IEEE Xplore](https://doi.org/10.1109/CCCI70434.2026.11835201) |
| **OFFZONE 2026**, трек AppSec.Zone | «ZeroFalse для SAST: локальные LLM, evidence-gate и triage без галлюцинаций» | **Принято 14 июля 2026**, доклад состоялся 20–21 августа |

### На рассмотрении

| Площадка · Venue | Работа · Work | Состояние |
|---|---|---|
| **ZeroNights 2026** | «Не верь LLM на слово: как прикрутить SAST, CWE и уламывание локальной модели» | Заявка получена 6 июня 2026, решения пока нет |

### Отклонено

| Площадка · Venue | Работа · Work | Решение |
|---|---|---|
| **CODE BLUE 2026** | *From Confident Guessing to Auditable Decisions: Local LLM Triage Inside a Closed Perimeter* | Отказ 2 сентября 2026 (подано 26 июля) |
| **No Hat 2026** | *From a Bag of False Positives to a Verdict: Local-LLM SAST Triage on a Single Consumer GPU* (#46) | Отказ 5 августа 2026 (подано 7 июня) |
| **Pass the SALT 2026** | *Evidence, Not Guesswork: Precision-First SAST Triage with Self-Hosted Open LLMs* | Отказ 27 апреля 2026 (подано 31 марта) |
| **Standoff Talks**, 18–19.06.2026 | ZeroFalse / LLM-триаж SAST | Подано, доклад не отобран |

### Перенесено и отложено

| Площадка · Venue | Работа · Work | Состояние |
|---|---|---|
| **Positive Hack Days Fest** | «ZeroFalse: доказательный LLM-триаж SAST в CI/CD (precision-first без галлюцинаций)» | Заявка подана 3 марта 2026; на следующий день организаторы объявили о переносе фестиваля на 2027 год. Взамен предложены ёPRSTCON и Standoff Talks |
| **РИ-2026**, СПб, 28–30.10.2026 | «Метод отбора классов дефектов для контролируемой автоматизации триажа SAST-срабатываний локальной языковой моделью» | Тезисы готовы, заявка не подавалась — материал свободен для другой площадки |

## Исследовательские линии · Research lines

- **ZeroFalse / property-based triage** — вердикт по уликам, `Unknown` как безопасный отказ, post-валидация, CWE-специфичные политики, метрики precision / recall / unknown rate / dangerous misses.
- **Контекстное окно как архитектурное ограничение** — паспортное, операционное и полезное окно; бюджет промпта; лестница деградации, снимающая необязательные правила раньше улик.
- **AI в арсенале нарушителя** — классификация угроз, где ИИ одновременно инструмент атаки и её объект.
- **Безопасность ИИ-агентов** — OWASP Top 10 и OWASP LLM Top 10 применительно к продуктовой разработке; паттерны поведения агентов; оптимизация потребления токенов в агентных системах.
- **Безопасность Kubernetes и контейнерной инфраструктуры** — конфигурации, политики допуска, безопасность образов и сборочного конвейера.

---

## Профили и ссылки · Profiles and links

- Google Scholar — https://scholar.google.com/citations?user=iH0LwcAAAAAJ
- Персональный сайт — https://eljees.github.io
- LinkedIn — https://www.linkedin.com/in/yury-tumanov-bb55b531/
- [Telegram · @psychodrake](https://t.me/psychodrake) · [WeChat · el'Aria (QR)](https://eljees.github.io/assets/contacts/wechat.png) · WeChat ID `wxid_r58tngr3n41322`
- ёPRSTCON 2026, доклад — https://www.yoprstcon.ru/articles_manual_locB_html/11-zerofalse-llm-triage.html
- OFFZONE 2026, страница доклада — https://offzone.moscow/program/zerofalse-for-sast-local-llms-evidence-gating-and-triage-without-hallucinated-verdicts/
- OFFZONE 2026, видео: [YouTube](https://www.youtube.com/watch?v=1-k3_9xWoNc) · [VK Видео](https://vkvideo.ru/video-172362100_456239390)
- OFFZONE 2026, презентация — https://eljees.github.io/slides/Tumanov_ZeroFalse_OFFZONE_2026.pdf
- ISCRA Talks 2026, программа — https://iscra-talks.ru/#tracks
- ISCRA Talks 2026, презентация — https://eljees.github.io/slides/Tumanov_ZeroFalse_ISCRA_2026.pdf
- Positive Hack Days 2024, запись — https://vk.com/video-28022322_456240844
- OSday 2022, запись (с 7:26:14) — https://youtu.be/IZNjxJoBg-c?t=26774
- Защита кандидатской, 2012 — https://vk.com/video196891_167335441
- Хабр, «Звезда в машинном тумане», 30.07.2026 — https://habr.com/ru/companies/rostelecom/articles/1064994/
- Хабр, «False positive под небом цвета телевизора…», 16.07.2026 — https://habr.com/ru/companies/rostelecom/articles/1059670/
- БИТ, статья 2010 — https://bit.mephi.ru/index.php/bit/article/view/791
