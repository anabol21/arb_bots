# NOW

Снимок на 2026-12-06 ~09:45 МСК. Каждая секция — зона своего агента, чужие секции не переписывать.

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

- gear23 / B2.3 live canary, pool11 dyn-лаунчер, обёртка PID 2331711, бот 2331712, запущен 03.12 22:29 МСК (аптайм ~36 ч на 05.12 10:42); рестартов 04.12 нет, halts нет, ERROR за 04.12 нет. ВНИМАНИЕ: private/trade-канал OKX не восстанавливается с 04.12 ~13:57 МСК (warm_loop_reseed_failed, реконнекты каждые ~5 с, ConnectionError), на 05.12 10:42 МСК всё ещё в цикле; отправки на OKX заблокированы, требуется разбор Мишей/головой.
- Пул 50 из 60 (база 7 + 43 extras; 05.12 10:10 МСК добавлены TRIA, COMP, COAI, LAB; пропущены JCT, FET: no_complete_meta; 04.12 UB). 1x подтверждён у всех четырёх новых, прогрев live_catchup 10:15 МСК; 0G без прогрева с 27.11; gear23_metadata_prefetch_failed (RuntimeError) у новых монет 10:10 МСК.
- Позиций нет.
- completed_cycles 3 (счётчик с рестарта 03.12).
- 04.12: закрыто 3 сделки (AXIS long, BIGTIME long ×2), net -$0.0020, среднее -$0.0007; гросс +$0.2729 → после комиссий +$0.1816 → после funding -$0.0020 (funding: OKX +$0.1114, Bybit -$0.2950, съел Bybit); funding сходится с Bybit closedPnl и private WS.
- Мониторинг: утренний дайджест ~10:30 МСК, эта секция обновляется после дайджеста.
- size_check только по L1. REST бирж только для разовой сверки funding/PnL.

## Ops / collector (голова)

Сервер, утренний снимок, скрипты юнитов. Живые ордера и would_send не веду. Архитектура: `docs/`.

- Вектор: держать D зелёным (collector/compact/backup) как базу под would_send canary → 2.2 → 2.3 (готово) → **3** → 3.4… из [roadmap.md](roadmap.md); параллельно gear23 live (бот, динамический пул).
- Хост: uptime ~23 сут (перезагрузка 13.11 05:15 МСК), load ~0.3–0.6, диск 44/79G (58%, свободно ~33G), RAM used ~2.8–3.3G. `spread-collector-next` (PID 917, active с 05:15 МСК 13.11, рестартов нет, 205 пар в heartbeat, failures=0, rejected=0). Таймеры compactor/backup/discovery/top10/ops-metrics/pool-dyn-append активны. Ops за 24ч: CPU host ср. ~9% / пик ~29%, RAM used ср. ~3.0 GiB / пик ~4.2 GiB, egress (tx) ~11.0 GiB.
- В журнале collector за 24ч `reconnect_budget_exceeded` почти нет (2 записи; позавчера ~6.8k по Bybit orderbook.1); на heartbeat и failures не влияет.
- Юнит `spread-collector-next`, код `/root/spread_staging`, данные `/data/live`. `/root/spread_staging` не git-checkout, SHA нет. Деплоев кода и рестартов за сутки не видно. Старый `spread-collector` inactive/disabled. Main `8296100`, roadmap.md без изменений с 12.11.
- would_send-prod inactive/disabled. θ K=1 canary inactive/disabled.
- gear23 live (зона бота): процесс вне systemd, PID 2331712 (`python -m app.bot`), запущен 03.12 22:29 МСК (аптайм ~2 сут 11 ч), рестартов с тех пор нет; код `/root/b-private-b-exp/response-manager-code/gear23-b2.3-...`. Таймер `spread-canary-pool-dyn-append` идёт через drop-in `pool11.conf`; ближайший запуск 10:10 МСК.
- Backup (rclone в `backup1tb:spread-compacted`) по факту доставки: **D по backup зелёный** — за 24ч 288 ok / 0 fail (норма ~9), неотправленных `*.parquet` в корне `/data/compacted` 0, последний успешный transfer 06.12 09:38 МСК.
- `systemctl --failed` пуст. Ops PNG на хосте (`ops_digest_24h.png`) от 26.11, не обновлялся. Топ-10 (rolling 24ч до 09:10 МСК, 203 монеты в скоринге, слотов 287/289): MEME VANA BTW AXIS FET BIGTIME AEON DNA UB JCT (MEME std ~55 bps).
