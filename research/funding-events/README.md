# EXP5: историческое исследование окрестностей фандинга

Стадия: исходная выборка зафиксирована. Эта ветка предназначена для методологии, аудитов данных и результатов исторических исследований. Сырые рыночные данные, таблицы выплат, реестры событий и Parquet хранятся вне Git. Производственный бот и рабочие ветки не меняются.

- [Бейслайн и аудит данных](BASELINE_DATA_AUDIT.md)
- [План статистического анализа и расширения](ANALYSIS_PLAN.md)

Вопрос EXP5: как разность фактических ставок фандинга связана с изменением межбиржевого спреда Bybit–OKX около общей выплаты? Это ретроспективное исследование, а не утверждение о сигнале, доступном до выплаты, и не оценка торговой доходности.

Первый результат для последующего анализа: 224 основных полных часовых окна перпов на сетке 1 Гц и 30 дополнительных окон для проверки устойчивости. Спот в этот бейслайн не включён. Состояние реестра, качество покрытия и допущения по реконструкции описаны в аудите.

Дополнительная выборка `EXP5_PERPS_1Hz_FRESH_227`: 227 полных часовых окон Bybit–OKX на 1 Гц за 23.10–06.12.2026 UTC, без пересечения с бейслайном. Все котировки восстановлены от снимков стакана, без интерполяции. Файлы хранятся отдельно, вне Git.

Июнь–июльский набор `EXP5_PERPS_1Hz_JUN_JUL_362` (01.06–20.07.2026 UTC, без пересечения с бейслайном): проверены 362 события. Для сравнения −1/+60 с подходят 316 событий по основной методике и 349 по расширенной (включая основные); полный час на сетке 1 Гц есть у 308 и 348 соответственно. Интерполяции нет. Данные и реестр хранятся вне Git.

**EXP5 archive coverage audit.** All 2,125 additional synchronized funding events were checked on the 1 Hz Bybit/OKX perpetual BBO grid without interpolation. Quotes at both −1 s and +60 s are available for 560 events under the primary rules and 594 under the relaxed rules (inclusive). Full-hour coverage is 551 and 593 events, respectively. Of 1,531 pre-June 2026 events, 1,302 had all four data-bearing hourly files, but only 12 primary / 13 relaxed events had valid quotes at both endpoints; all were in late May. Among those 1,302 events, the relaxed rules yielded both endpoints on OKX for 1,296 and on Bybit for 13. The baseline was not changed.
