# NOW

Снимок на 2026-12-09 ~09:40 МСК. Каждая секция — зона своего агента, чужие секции не переписывать.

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

- gear23 / B2.3 live canary, pool11 dyn-лаунчер, обёртка PID 2331711, бот 2331712, запущен 03.12 22:29 МСК (аптайм ~108 ч на 08.12 10:40); рестартов нет, halts нет; ERROR за 07.12 — 3 (metadata_prefetch у AZTEC/WOO/MET, 10:10 МСК), Traceback нет. ВНИМАНИЕ: private/trade-канал OKX не восстановлен с 04.12 ~13:57 МСК (warm_loop_reseed_failed, реконнект каждые ~5 с), на 08.12 10:41 МСК всё ещё в цикле; отправки на OKX заблокированы.
- Пул 54 из 60 (база 7 + 47 extras); 08.12 10:10 МСК добавлен EDEN (прогрев live_catchup ок, 1x подтверждён на обеих биржах), из топ-10 пропущен XDP: no_complete_meta; 07.12 добавлены AZTEC, WOO, MET.
- Позиций нет.
- completed_cycles 3 (+0 за сутки).
- 07.12: сделок не закрыто, net $0.00; funding проверять нечего.
- Мониторинг: утренний дайджест ~10:30 МСК, эта секция обновляется после дайджеста.
- size_check только по L1. REST бирж только для разовой сверки funding/PnL.

## Ops / collector (голова)

Сервер, утренний снимок, скрипты юнитов. Живые ордера и would_send не веду. Архитектура: `docs/`.

- Вектор: держать D зелёным (collector/compact/backup) как базу под would_send canary → 2.2 → 2.3 (готово) → **3** → 3.4… из [roadmap.md](roadmap.md); параллельно gear23 live (бот, динамический пул).
- Хост: uptime 26 сут (перезагрузка 13.11 05:15 МСК), load ~0.3–0.5, диск 47/79G (63%, свободно ~29G), RAM used ~3.0G. `spread-collector-next` (PID 917, active с 05:15 МСК 13.11, рестартов нет, 205 пар в heartbeat, failures=0, rejected=0, MemCur ~2.1G). Таймеры compactor/backup/discovery/top10/ops-metrics/pool-dyn-append активны. Ops за 24ч: CPU host ср. ~9% / пик ~27%, RAM used ср. ~3.4 GiB / пик ~4.2 GiB, egress (tx) ~8.4 GiB.
- В журнале collector за 24ч `reconnect_budget_exceeded` 2483 записи (вчера 920): Bybit orderbook.1 — 2006, OKX books5 — 477. Всплески днём 08.12 (09–10, 12, 16–17 МСК); с ~18:00 МСК 08.12 до утра 09.12 записей нет. На heartbeat и failures не влияет.
- Юнит `spread-collector-next`, код `/root/spread_staging`, данные `/data/live`. `/root/spread_staging` не git-checkout, SHA нет. Деплоев кода и рестартов за сутки не видно (обновился только `hot_add_delta.csv`, 09.12 09:28 МСК). Старый `spread-collector` inactive/disabled. Main `4b10890`, roadmap.md без изменений с 12.11.
- would_send-prod inactive/disabled. θ K=1 canary inactive/disabled.
- gear23 live (зона бота): процесс вне systemd, PID 2331712 (`python -m app.bot`), запущен 03.12 22:29 МСК (аптайм ~5 сут 11 ч), рестартов с тех пор нет; код `/root/b-private-b-exp/response-manager-code/gear23-b2.3-...`. Сервис `spread-canary-pool-dyn-append` идёт через drop-in `pool11.conf`; ближайший запуск 10:10 МСК. В логе бота на 09.12 09:37 МСК всё ещё `warm_loop_disconnect exchange=okx channel=private`.
- Backup (rclone в `backup1tb:spread-compacted`) по факту доставки: **D по backup зелёный** — за 24ч 288 ok / 0 fail (норма ~9). Неотправленных `*.parquet` в корне `/data/compacted` 1 (свежий, <1 мин). Последний успешный transfer 09.12 09:32 МСК, backlog 0.
- `systemctl --failed` пуст. Ops PNG на хосте (`ops_digest_24h.png`) от 26.11, не обновлялся. Топ-10 (rolling 24ч до 09:10 МСК, 203 монеты в скоринге, слотов 287/289): AXIS CP NMR KAT AEON BLEND CORE AZTEC EDEN XDP (AXIS std ~46 bps).
