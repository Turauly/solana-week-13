# Неделя 13 · Позиция в CLMM-пуле · RWA / Stablecoin

Сквозной проект «Liquidity Vault». Средства в vault начинают работать: **vault сам становится
провайдером ликвидности** — открывает позицию в CLMM-пуле, NFT позиции принадлежит PDA vault.

## Что сделано (поверх недель 8–12)

Все действия — только для администратора, файл [`position.rs`](programs/liquidity_vault/src/instructions/position.rs):

| Действие | Инструкция | CPI в Raydium |
|---|---|---|
| Открыть позицию в диапазоне, задать максимум токенов | `open_clmm_position` | `open_position_v2` (NFT → PDA vault) |
| Собрать комиссии | `collect_fees` | `decrease_liquidity_v2(0)` |
| Закрыть позицию с минимумом (slippage) | `close_clmm_position(min0, min1)` | `decrease_liquidity_v2(всё)` + `close_position` |

Скрипты: [`w13_open_position.ts`](scripts/w13_open_position.ts) `--range 5`, [`w13_traffic.ts`](scripts/w13_traffic.ts) (обмены с другого кошелька), [`w13_collect_fees.ts`](scripts/w13_collect_fees.ts), [`w13_close_position.ts`](scripts/w13_close_position.ts).

## Сценарий 1: открыть → обмены → собрать комиссии → закрыть

| Шаг | Результат | Транзакция |
|---|---|---|
| Открыть позицию | **Диапазон ±5%: 0.9531 … 1.0555** (тики −480 … 540), ~2482 A + ~1966 B | [2uzsAo…](https://explorer.solana.com/tx/2uzsAotRq2LLFEqVAbt569t3eGCjooVwH7xi7nimMLkrGQ1ZgTHQJy5AaAfq5o1ei8sR8AmYdyTJg6oEurdvcFC3?cluster=devnet) |
| 6 обменов по 3000 с другого кошелька | цена осталась в диапазоне | — |
| Собрать комиссии | **+3.0746 A и +3.0746 B** | [44SPUd…](https://explorer.solana.com/tx/44SPUdh1oRrhh6yyPGz1PSf1yyd4nSFGZpN7j9DksjFWYi8j19wszt6SqqTEF5uNVR7zrMUXWnjnD8yKh23SycUv?cluster=devnet) |
| Закрыть позицию | **вернулось 2461.07 A + 1986.83 B** | [2i7r3L…](https://explorer.solana.com/tx/2i7r3LrdHZq27htqpbSZUen78pLCU9oaeX2ZtJLFDgVUjfbXBgshPumBreYd4XTNFE6ryJMuAo6zwtvscnkaUoMW?cluster=devnet) |
| Весь B → A (перед выводом пользователей) | 2009.77 B → A | [LKhLwP…](https://explorer.solana.com/tx/LKhLwPN9ohEXz8iD8h7wYxv6VBWw9tTte1jWFzxnrY1NgfL3NvQ18nJ3kR82e5f6zfN1sMcgvXNwM3JVHEhpYjx?cluster=devnet) |

## Сценарий 2: ребалансировка

| Шаг | Результат | Транзакция |
|---|---|---|
| Позиция ±5% вокруг 1.0006 | 0.9474 … 1.0492 | [i3gQ5W…](https://explorer.solana.com/tx/i3gQ5WLsxosxrsJ9bBo4Y7AXwKmfffbrmQ9frnZzPhTeYCYL2WNWfy7eRmohtNd84sVwQnf3iQr7J1wkVqJCyuY?cluster=devnet) |
| Крупный обмен сдвинул цену за диапазон | 1.0006 → **1.0665** | [5bEfqf…](https://explorer.solana.com/tx/5bEfqfvdp8bYAr6xzWxosinkeN8ZZjQmt7HkwJ4wotwnM1rQG883BL7REAw7ebD689sdWB3TQRDnTeQ9S76U8kEg?cluster=devnet) |
| Закрыть старую | **468.78 A и 0 B** — выше диапазона всё в token1 | [2DjSzn…](https://explorer.solana.com/tx/2DjSznELWxnbrLnYvBEHm2Egrd8vGh7m6Np3NNvB1LYfQvpKfxVjT9wrYDxfEqdu1x5ovPZ1E2FVh1Vne8VYWBLU?cluster=devnet) |
| Новая позиция вокруг новой цены | 1.0121 … 1.1140 | [3ygTcV…](https://explorer.solana.com/tx/3ygTcVmokdiN2Ei316J3AHVDYpXVsLBat6i2pkJuEy1SpeNgsLkE7ZwHRtUHE1tW4M5E9mjrGin6aG27MmSeJC9D?cluster=devnet) |
| Итог | **цена share 1.0136 A (+1.36%)** | — |

**Упрощение учебной версии:** пока средства в позиции или во втором токене, `deposit`/`withdraw`
запрещены (`PositionOpen` / `SecondTokenNotEmpty`) — перед выводом админ закрывает позицию и меняет B обратно в A.

## Задание силлабуса «RWA, Stablecoins и платежи»

[`rwa/README.md`](rwa/README.md) — **tKZT**: тенге-стейблкоин для трансграничных переводов. Дизайн продукта
(участники, архитектура, резервы, регулирование, риски, бизнес-модель) и прототип на Token-2022 в devnet:
KYC через `DefaultAccountState = Frozen`, комиссия `TransferFee`, `PermanentDelegate`, метаданные.
Перевод на счёт без KYC отклоняется. Запуск: `npx ts-node rwa/prototype.ts`.

## Проверьте себя

**Почему соотношение токенов зависит от положения цены в диапазоне?** Ниже текущей цены ликвидность хранится в одном токене, выше — в другом. Цена у нижней границы → позиция почти вся в token0, у верхней — в token1, посередине — смесь.

**Что будет, если цена уйдёт выше верхней границы?** Позиция целиком превратится в token1 и перестанет зарабатывать (у нас: 468.78 A и 0 B).

**Зачем ребалансировка и кто её делает?** Чтобы ликвидность снова была около цены и зарабатывала комиссии. Делает администратор vault: закрыть позицию → выровнять пропорцию обменом → открыть новую вокруг новой цены.

## Как запустить

Сборка — в WSL Ubuntu (Anchor под Windows работает плохо). Инструменты: Rust, Solana CLI 2.1.21, Anchor CLI 0.31.1, Node 22.

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
sh -c "$(curl -sSfL https://release.anza.xyz/v2.1.21/install)"
cargo install --git https://github.com/coral-xyz/anchor --tag v0.31.1 anchor-cli --locked
solana-keygen new -o ~/.config/solana/id.json   # кошелёк живёт в WSL, не в репозитории
solana config set --url devnet
```

```bash
npm install
anchor build
anchor test                                   # тесты на локальном валидаторе
anchor deploy --provider.cluster devnet       # деплой в devnet (нужно ~2.5 devnet SOL)
```

Devnet SOL: https://faucet.solana.com (вход через GitHub поднимает лимит) или `bash scripts/get-devnet-sol.sh`.

> Если `anchor build` ругается на `edition2024`: lock-файл должен быть собран под rustc 1.79
> (platform-tools Solana 2.1): `CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS=fallback cargo generate-lockfile && cargo update -p blake3 --precise 1.5.5`.

Ключи и seed-фразы в репозиторий не попадают (`.gitignore`). Работаем только в localnet / devnet.
