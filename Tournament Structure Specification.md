
## Контекст


У ЛЧ 2024/25 і 2025/26 замість класичного групового етапу використовується єдина лігова фаза на 36 команд, де кожен клуб грає 8 матчів, топ-8 проходять одразу в 1/8 фіналу, а місця 9–24 ідуть у стикові матчі; окремо є кваліфікаційні раунди у два матчі до старту основної стадії.

## Мета проєктування

Поточна логіка сайту підходить для "регулярних ліг" з однією таблицею standings, календарем і статистикою сезону, але цього недостатньо для кубкових і змішаних турнірів, де один сезон складається з кількох різних стадій з різними правилами ранжування та проходу далі. Останні великі турніри це добре показують: ЧС-2022 мав 32 збірні, 8 груп по 4 команди, а далі класичний knockout bracket на 16 команд; натомість ЛЧ 2024/25 і 2025/26 мають кваліфікацію, єдину лігову фазу і далі окремий play-off та стандартні раунди на виліт.

## Що саме треба додати

Потрібно перейти від моделі "season = одна standings table" до моделі "season = набір stage", де кожен етап має власний тип, правила і UI-представлення. Мінімальний набір типів етапів такий:

- **Regular league stage** — одна або кілька таблиць, подвійне коло, очки, різниця м'ячів, повна турнірна таблиця.
- **Qualification stage** — кілька кваліфікаційних раундів, часто home/away, вибування після двоматчевих протистоянь; у ЛЧ 2025/26 всі відбіркові раунди й плей-офи кваліфікації граються у два матчі.
- **Group stage** — кілька груп, у кожній своя таблиця, правила tie-break, кількість команд що проходять далі; саме так побудований ЧС-2022, де з кожної з 8 груп виходили по 2 збірні.
- **League phase** — одна велика таблиця, але не всі грають з усіма; саме такий формат має ЛЧ 2024/25 і 2025/26: 36 команд, 8 матчів на клуб, одна загальна таблиця.
- **Knockout stage** — сітка 1/16, 1/8, 1/4, 1/2, фінал; потрібно підтримати single-leg і two-leg tie, aggregate score, extra time, penalties.
- **Hybrid tournament** — комбінація qualification → league/group → knockout, що якраз і треба для ЛЧ та чемпіонатів світу.

## Дані і модель

Ключове завдання — розбити сутності так, щоб формат турніру задавався конфігурацією, а не окремим кодом під кожне змагання. Для ЛЧ 2025/26 UEFA прямо розділяє турнір на qualifying rounds, league phase, knockout phase play-offs, round of 16, quarter-finals, semi-finals і final, тобто сама структура вже підказує правильну доменну модель.

### Базова схема сутностей

- `Tournament`
- `Season`
- `Stage`
- `StageGroup`
- `StandingTable`
- `StandingRow`
- `Match`
- `MatchLeg`
- `Tie`
- `QualificationPath`
- `AdvancementRule`

### Що важливо в Stage

- `stage_type`: `league`, `group`, `league_phase`, `knockout`, `qualification`
- `ordering`: порядок у сезоні
- `parent_stage_id`: якщо етап вкладений або породжений іншим
- `advancement_config`: хто проходить далі, хто вибуває, хто переходить у інший stage
- `ranking_rules`: очки, tie-breaks, goal difference, head-to-head
- `two_legged`, `has_aggregate`, `has_penalties`, `neutral_venue`

### Приклади структури етапів

**ЧС-2022:** `Group Stage` → 8 `StageGroup` → `Round of 16` → `Quarter-finals` → `Semi-finals` → `Final`.

https://www.flashscore.com/football/world/world-cup/standings/YyMwYpM0/draw/
https://www.espn.com/soccer/table/_/league/fifa.world

**ЛЧ 2025/26:** `First Qualifying Round` → `Second Qualifying Round` → `Third Qualifying Round` → `Play-offs` → `League Phase` → `Knockout Phase Play-offs` → `Round of 16` → `Quarter-finals` → `Semi-finals` → `Final`.

https://www.flashscore.com/football/europe/champions-league/standings/AVQmlDZu/draw/
https://www.espn.com/soccer/standings/_/league/uefa.champions

## Логіка відображення на сайті

На рівні UI не можна більше показувати один шаблон "таблиця сезону". Для таких турнірів потрібен stage-aware інтерфейс, де сторінка сезону є контейнером для навігації по етапах, а не самим джерелом даних.

### Пропонована структура сторінки турніру/сезону

- **Overview** — короткий опис формату, кількість команд, поточна стадія.
- **Stages** — таймлайн усіх етапів.
- **Standings** — показувати лише для `league`, `group`, `league_phase`.
- **Groups** — окрема вкладка, якщо груп більше однієї.
- **Bracket** — для `knockout` та `qualification`.
- **Fixtures & Results** — фільтр по stage, group, round.
- **Qualification paths** — якщо турнір має champions path / league path або аналогічні гілки.
- **Stats** — агреговані дані по всьому сезону або по окремому stage.

### Для ЛЧ 2024/25 і 2025/26 на сторінці треба окремо впровадити як окремі підтурніри

- qualification rounds;
- main league phase table;
- knockout phase play-offs;
- classic bracket after round of 16.

## ТЗ для розробки

1. Переробити доменну модель турніру: season має містити масив stages, а не одну standings table.
2. Додати типи stage: `qualification`, `group`, `league_phase`, `knockout`, `league`.
3. Реалізувати окремі рендерери:
   - table renderer для ліг, груп і league phase;
   - bracket renderer для knockout/qualification;
   - mixed season navigator для турнірів із кількома форматами.
4. Додати advancement engine:
   - top N teams advance;
   - teams to playoff;
   - home/away aggregate winner;
   - extra time / penalties winner.
5. Додати підтримку кількох таблиць у межах одного stage, бо групові етапи мають окремі standings по кожній групі.
6. Додати support для single unified table без повного round-robin, як у ЛЧ 2024/25+, де є одна таблиця, але не всі грають з усіма.
7. Додати season timeline і breadcrumbs, щоб користувач бачив: Qualification → League Phase → Play-offs → Round of 16 → Final.
8. Додати API-фільтри: `season`, `stage`, `group`, `round`, `tie`, `matchday`.
9. Додати SEO-friendly URL-структуру, наприклад:
   - `/tournament/uefa-champions-league/2025-26`
   - `/tournament/uefa-champions-league/2025-26/league-phase`
   - `/tournament/uefa-champions-league/2025-26/knockout-play-offs`
   - `/tournament/fifa-world-cup/2022/group-stage/group-a`
   - `/tournament/fifa-world-cup/2022/bracket`
10. Передбачити CMS/admin-інтерфейс для ручного створення stage tree, бо частина турнірів має нестандартний формат навіть у межах одного бренду турніру.

## Приклади для реалізації

### Ліга чемпіонів 2024/25

- новий формат на 36 команд;
- одна league phase table;
- 8 матчів на команду;
- топ-8 одразу в 1/8;
- місця 9–24 у knockout phase play-offs.

### Ліга чемпіонів 2025/26

- збережений той самий базовий формат;
- перед league phase є чотири кваліфікаційні раунди;
- після league phase йдуть knockout phase play-offs, 1/8, 1/4, 1/2, фінал.

### Чемпіонат світу 2022

- 8 груп по 4 команди;
- по 2 найкращі з групи виходять далі;
- далі класичний knockout bracket на 16 команд.

## Формулювання завдання для команди

Спроєктувати на soccerplayer.co універсальну систему відображення футбольних турнірів, яка підтримує не лише регулярні ліги з однією загальною таблицею, а й багатостадійні кубкові та гібридні змагання: кваліфікацію, групові етапи, єдину league phase, стикові раунди та play-off/bracket. Система має коректно покривати кейси UEFA Champions League 2024/25–2025/26 та FIFA World Cup 2022, включно з окремими standings, переходами між етапами, двоматчевими протистояннями, aggregate scoring і візуалізацією сітки плей-оф.
