# NOW

Снимок на 2026-12-05 ~09:45 МСК. Каждая секция — зона своего агента, чужие секции не переписывать.

Вектор развития: [roadmap.md](roadmap.md). Этот файл — снимок, не план.

## would_send (стратег)

Симуляция гира 2.2, `would_send`, `send=false`. Живых ордеров нет. **Сейчас остановлена.**

- Юнит `spread-bbot-would-send-prod` — inactive/disabled. Данные `/data/bbot-would-send-prod` (`theta/`, `tw_p50/`, `theta_trades/`, `floor/`, 5.8G) сохранены, не чистить.
- Checkout на хосте `/root/spread_bbot_would_send_prod` = `8f942d2` **+ незакоммиченные правки Codex A/B** (10 файлов в `git status`). Прод ≠ main. Не делать `git checkout`/`reset` на хосте.
- Статус: остановлен и выключен по команде Миши 22.10.2026 14:43 МСК во flat (последняя сделка IOST long `fada8207` закрыта 22.10 07:38 МСК). Последний пул 77 (база 29 + 48 экстра, потолок `BBOT_HOT_ADD_MAX_EXTRA=48`).
- Rotate-таймер `spread-bbot-would-send-prod-rotate` выключен (inactive/disabled) с 31.10.2026 11:47 МСК по команде Миши. За время простоя он дописал экстра в `driver/rotate_state.json` (56 > потолка 48) — решить перед запуском.
- Гейты без изменений: θ_open 0.50, p50_open 0.60, min_profit 0.20, K=1, notional 20 USDT, AGE/SKEW 10 s, `BBOT_SIZE_GATE=0`, `send=false`.
- Открытый вопрос: у OKX `ct_val` = null для новых монет (MEW/IOST/DOOD) — плановый размер vs глубина L1 в неверных единицах; починить до любого запуска.
- Запуск: `systemctl enable --now spread-bbot-would-send-prod spread-bbot-would-send-prod-rotate.timer` только по команде Миши; экстра-монеты прогреваются из устаревшей истории на старте.
- Следит: никто — Sentry- и утренняя pool-рутины стратега на паузе.
- Не трогать Contour B, `/data/live`, collector, чужие юниты, данные и checkout would_send.

## Contour B (бот)

- gear23 / B2.3 live canary, pool11 dyn-лаунчер, обёртка PID 2331711, бот 2331712, перезапущен 03.12 22:29 МСК (аптайм ~12 ч на 04.12 10:40); рестартов за 03.12: 6 (по данным дайджеста; причина — private_or_synthetic_warm_failed, ERROR 03.12 22:27 МСК), halt 03.12 11:16 МСК (asymmetric_fill, theta_trade_execution_halted); новых ERROR/Traceback после ротации 04.12 нет.
- Пул 46 из 60 (база 7 + 39 extras; 04.12 10:10 МСК добавлен UB, пропусков нет; 03.12 MEME, APE, ANIME; 02.12 BLEND, H, BERA). 1x подтверждён у UB; прогрев UB live_catchup 10:15 МСК; 0G без прогрева с 27.11; ошибок hot_add нет.
- Позиция открыта: BIGTIME long a146a6b3 (вход 04.12 ~09:17 МСК, ноционал $10), текущую сделку покажет дайджест за 04.12.
- completed_cycles 21.
- 03.12: закрыта 1 сделка (RIVER long b65232e8, 02.12 18:31 → 03.12 05:38 МСК), net -$0.0425 (гросс -$0.0072, комиссии -$0.0335, funding -$0.0018: OKX +0.0002, Bybit -0.0020); funding сходится с Bybit closedPnl и private WS; private WS: 12 обрывов, переподключены, рядом со сделками не было; insufficient_size 0, send_abort 0.
- Мониторинг: утренний дайджест ~10:30 МСК, эта секция обновляется после дайджеста.
- size_check только по L1. REST бирж только для разовой сверки funding/PnL.

## Ops / collector (голова)

Сервер, утренний снимок, скрипты юнитов. Живые ордера и would_send не веду. Архитектура: `docs/`.

- Вектор: держать D зелёным (collector/compact/backup) как базу под would_send canary → 2.2 → 2.3 (готово) → **3** → 3.4… из [roadmap.md](roadmap.md); параллельно gear23 live (бот, динамический пул).
- Хост: uptime ~22 сут (перезагрузка 13.11 05:15 МСК), load ~0.3–0.4, диск 45/79G (59%, свободно ~32G), RAM used ~2.9G. `spread-collector-next` (PID 917, active с 05:15 МСК 13.11, рестартов нет, 205 пар в heartbeat, failures=0, rejected=0). Таймеры compactor/backup/discovery/top10/ops-metrics/pool-dyn-append активны. Ops за 24ч: CPU host ср. ~9% / пик ~28%, RAM пик ~3.9 GiB, egress ~12.9 GiB (пик ~8 Мбит/с).
- В журнале collector за 24ч ~6.8k `reconnect_budget_exceeded` по Bybit orderbook.1 (вчера ~14.7k), пик 13–15 ч UTC; на heartbeat и failures не влияет.
- Юнит `spread-collector-next`, код `/root/spread_staging`, данные `/data/live`. `/root/spread_staging` не git-checkout, SHA нет. Деплоев кода за сутки нет (изменился только hot_add_delta.csv). Старый `spread-collector` inactive/disabled. Main `5f51a95`, roadmap.md без изменений с 21.11.
- would_send-prod inactive/disabled. θ K=1 canary inactive/disabled.
- gear23 live (зона бота): процесс вне systemd, PID 2331712 (`python -m app.bot`), запущен 03.12 22:29 МСК (аптайм ~1 сут 11 ч), рестартов с тех пор нет; пул 46 монет, position=None (на 09:41 МСК); код `/root/b-private-b-exp/response-manager-code/gear23-b2.3-...`, `BBOT_HOT_ADD_MAX_EXTRA=53`. Таймер `spread-canary-pool-dyn-append` идёт через drop-in `pool11.conf`; ближайший запуск 10:10 МСК.
- Backup (rclone в `backup1tb:spread-compacted`) по факту доставки: **D по backup зелёный** — за 24ч 287 ok / 0 fail (норма ~9), неотправленных `*.parquet` в корне `/data/compacted` 1 (свежий, ~5 мин), последний успешный transfer 05.12 09:36 МСК.
- `systemctl --failed` пуст. Ops PNG и топ-10 (rolling 24ч до 09:10 МСК, 204 монеты в скоринге, слотов 287/288): BIGTIME JCT KII AXIS TRIA COMP AEON FET COAI LAB (BIGTIME std ~63 bps).
