# NOW

Снимок на 2026-12-03 ~09:45 МСК. Каждая секция — зона своего агента, чужие секции не переписывать.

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

- gear23 / B2.3 live canary, pool11 dyn-лаунчер, обёртка PID 1222650, бот 1222651, запущен 23.11 17:38 МСК (аптайм ~9 сут 17 ч на 03.12 10:40); рестартов нет, halts нет, ERROR/Traceback за 02.12 нет.
- Пул 45 из 60 (база 7 + 38 extras; 03.12 10:10 МСК добавлены MEME, APE, ANIME, пропусков нет; 02.12 BLEND, H, BERA; 01.12 VANA, RE, RIVER, QTUM). 1x подтверждён у MEME, APE, ANIME; live_catchup виден только у ANIME (10:15 МСК); 0G без прогрева с 27.11; ошибок hot_add нет.
- Позиций нет (heartbeat 10:38 МСК, position=None). RIVER long b65232e8 (открыта 01.12 18:31 МСК) закрыта 03.12 05:38 МСК, войдёт в дайджест за 03.12.
- completed_cycles 21.
- 02.12: закрытых сделок нет, net $0; private WS: 6 обрывов (okx, 4 неудачных auth), переподключены, рядом со сделками не было; insufficient_size 1 (RIVER, выход), send_abort 0.
- Мониторинг: утренний дайджест ~10:30 МСК, эта секция обновляется после дайджеста.
- size_check только по L1. REST бирж только для разовой сверки funding/PnL.

## Ops / collector (голова)

Сервер, утренний снимок, скрипты юнитов. Живые ордера и would_send не веду. Архитектура: `docs/`.

- Вектор: держать D зелёным (collector/compact/backup) как базу под would_send canary → 2.2 → 2.3 (готово) → **3** → 3.4… из [roadmap.md](roadmap.md); параллельно gear23 live (бот, динамический пул).
- Хост: uptime ~20 сут 4 ч (перезагрузка 13.11 05:15 МСК). `spread-collector-next` (PID 917, active с 05:15 МСК 13.11, рестартов нет, 204 пары в heartbeat, failures=0, публикует батчами), таймеры compactor/backup/discovery/top10/ops-metrics/pool-dyn-append активны. В журнале за 24ч ~900 `reconnect_budget_exceeded` по Bybit orderbook.1 (отдельные монеты, wave_60s=0), на heartbeat и failures не влияет.
- Юнит `spread-collector-next`, код `/root/spread_staging`, данные `/data/live`. `/root/spread_staging` не git-checkout, SHA нет: крутится задеплоенное дерево. Деплоев кода за сутки не видно (изменился только hot_add_delta.csv, 09:23 МСК). Старый `spread-collector` inactive/disabled. Main `de1b73d`, roadmap.md без изменений с 12.11.
- gear23 live (зона бота): PID 1222651, запущен 23.11 17:38 МСК (аптайм ~9 сут 16 ч), рестартов нет; пул 42; позиций нет (position=None на 09:42 МСК), RIVER long b65232e8 закрыт 03.12 05:38 МСК (close_min_profit), completed_cycles 21. Юнит `spread-bbot.service` (старый stub) disabled. Таймер `spread-canary-pool-dyn-append` идёт через drop-in `pool11.conf` (скрипт `/root/pool12/dyn/canary_pool_dyn11_append.py`, откат: удалить drop-in и daemon-reload); ближайший запуск 10:10 МСК.
- Backup (rclone в `backup1tb:spread-compacted`) по факту доставки: **D по backup зелёный** — за 24ч 288 ok / 0 fail (норма ~9), неотправленных `*.parquet` в корне `/data/compacted` 0, последний успешный transfer 03.12 09:38 МСК.
- Ночной compact gear23 и θ K=1 03.12 03:15 МСК отработали по таймерам, `systemctl --failed` пуст.
- Топ-10 volatile 03.12 отработал 09:10 МСК (203 монеты в скоринге, слотов 288/289): MEME BARD CORE AXIS CP AEON VANA APE H ANIME (MEME std ~173 bps, с большим отрывом).
- Соседи на хосте (не веду): `spread-bbot-would-send-prod` inactive/disabled; θ K=1 canary inactive/disabled, oneshot не запускал; gear23 live работает.
- Ops сейчас: load ~0.6, RAM занято ~2 из 16 GiB (остальное page cache); за 24ч CPU ср. 6.6% / пик 32%, RAM пик 3.7 GiB, egress ~8.1 GiB tx. Диск 41/79G (54%), свободно ~36G. Данные материализуются в `/data/live`, затем compact в `/data/compacted`, копия — `backup1tb:spread-compacted`.
- Слежу я (голова), утренний дайджест ~9:32 МСК. @бот — Contour B / gear23 live, @стратег — would_send. Sentry ops отдельно, не эта секция.
- Не поднимать старый collector. Чужие data root не чищу без явного OK. Утренний ops-снимок NOW.md коммичу сразу в main. Прочий патч в NOW.md и на сервер — только после явного «да».
