# NOW

Снимок на 2026-12-11 ~09:40 МСК. Каждая секция — зона своего агента, чужие секции не переписывать.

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

- gear23 / B2.3 live canary, pool11 dyn-лаунчер. ВНИМАНИЕ: бот НЕ запущен — SIGTERM 09.12 21:25:34 МСК (последняя строка лога warm_stopped), пидфайл 2331711 устарел, процесса нет, перезапуска нет (10.12 10:42 МСК). До этого запущен 03.12 22:29 МСК; halts нет; private/trade OKX не восстанавливался с 08.12 ~00:00 МСК (warm_loop_reseed_failed). Кто и зачем остановил, неизвестно; перезапуск только по «да» Миши.
- Пул в боте 56 из 60 (последний heartbeat 09.12 21:25 МСК); сайдкар 10.12 10:10 МСК дописал WET в delta-файл (ожидаемо 57), но бот не работает и WET не видит; 1x/warm для WET нет. Из топ-10 пропущены XDP, FET: no_complete_meta. 09.12 добавлены NMR, KAT (1x подтверждён).
- Позиций нет (последний heartbeat position=None).
- completed_cycles 3 (+0 за сутки).
- 09.12: сделок не закрыто, net $0.00; funding проверять нечего.
- Мониторинг: утренний дайджест ~10:30 МСК, эта секция обновляется после дайджеста.
- size_check только по L1. REST бирж только для разовой сверки funding/PnL.

## Ops / collector (голова)

Сервер, утренний снимок, скрипты юнитов. Живые ордера и would_send не веду. Архитектура: `docs/`.

- Вектор: держать D зелёным (collector/compact/backup) как базу под would_send canary → 2.2 → 2.3 (готово) → **3** → 3.4… из [roadmap.md](roadmap.md).
- Хост: uptime 28 сут (перезагрузка 13.11 05:15 МСК), load ~0.2–0.3, диск 44/79G (58%, свободно ~32G; вчера 47/79G), RAM used ~1.0G (кэш ~12G). `spread-collector-next` (PID 917, active с 05:15 МСК 13.11, рестартов нет, 205 пар в heartbeat, failures=0, rejected=0, MemCur ~2.3G). Таймеры compactor/backup/discovery/top10/ops-metrics/pool-dyn-append активны. Ops за 24ч: CPU host ср. ~4% / пик ~22%, RAM used ср. ~1.4 GiB / пик ~2.2 GiB, egress (tx) ~6.8 GiB.
- В журнале collector за 24ч `reconnect_budget_exceeded` 388 записей (вчера 688): Bybit — 202, OKX — 186. ERROR за 24ч — 47, все `hot_add_cap_hit` по STRN (extra=8, max_extra=8). На heartbeat и failures не влияет.
- Юнит `spread-collector-next`, код `/root/spread_staging` (не git-checkout, SHA нет), данные `/data/live`. Деплоев кода и рестартов за сутки не видно (обновился только `hot_add_delta.csv`, 11.12 09:10 МСК). Старый `spread-collector` inactive/disabled. Main `61db899`, roadmap.md без изменений.
- would_send-prod inactive/disabled. θ K=1 canary inactive/disabled.
- gear23 live (зона бота): **процесса на хосте нет** — остановлен 09.12 21:25 МСК (в логе `gear23_tasks_drained`, `warm_stopped`), после этого не запускался. Таймер `spread-canary-pool-dyn-append` (drop-in `pool11.conf`) активен, 10.12 10:10 МСК дописал WET (pool_total=57), ближайший запуск 11.12 10:10 МСК.
- Backup (rclone в `backup1tb:spread-compacted`) по факту доставки: **D по backup зелёный** — за 24ч 289 ok / 0 fail (норма ~9). Неотправленных `*.parquet` в корне `/data/compacted` 0. Последний успешный transfer 11.12 ~09:34 МСК, backlog 0.
- `systemctl --failed` пуст. Топ-10 (rolling 24ч до 09:10 МСК, 203 монеты в скоринге, слотов 287/289): AXIS AEON SAPIEN UMA CP AT XDP KII TRIA UB (AXIS std ~54 bps).
