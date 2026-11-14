<!--
title: Token disambiguation & cash-out — turning mined PRL into money
description: Why mined Pearl PRL is not the Binance PRL, the CEX route via BigONE (big.one, PEARL/USDT, native prl1p deposit, USDT-TRC20 out), the bridge→WPRL→DEX/OTC alternatives, a fee comparison (BigONE vs lordofpearls vs pearl-otc vs bridge), the Ethereum gas math behind withdrawal cost, and the "how much to accumulate before cashing out" break-even.
language: [en, zh]
updated: 2026-11-14
tags: [cashout, bigone, kryptex, cex, trc20, wprl, bridge, otc, uniswap, gas, perle, disambiguation]
-->

# 03 · Tokens & cash-out / 代币辨析与变现

> ⚠️ The expensive mistake: **do not send native PRL to a deposit address that is not `prl1p…`.** On BigONE, send only after the PEARL deposit address starts with `prl1p`. Binance / OKX / Gate / Bitget / MEXC "PRL" deposits are not this coin.
> ⚠️ 最贵的错误：**不要把原生 PRL 充到不是 `prl1p…` 的地址。** 在 BigONE，要等 PEARL 充值地址以 `prl1p` 开头再转。币安 / 欧易 / Gate / Bitget / MEXC 的 “PRL” 充值不是这枚币。

## 1. There are several "PRL" — don't confuse them / "PRL" 有好几个，别混

| Token / 代币 | What / 是什么 | Where / 在哪 |
|---|---|---|
| **Pearl Research (PRL)** ← *you mine this* / *你挖的是这个* | Native coin of Pearl L1 (PoUW); addresses `prl1p…` | BigONE (`big.one`) PEARL/USDT. On the exchange the ticker is PEARL; on chain it is still PRL. A deposit address that is not `prl1p…` is the wrong asset |
| **Perle (PRL)** | A different project on Solana | Was on Binance, **delisted 2026-04-28** / 曾在币安，**已下架** |
| Scam clones / 山寨 | Same-ticker tokens on DEXes (e.g. Base) | Avoid / 避开 |

**Rule / 铁律:** ticker alone is meaningless. Verify project + chain + contract address every time. A "price page" on CoinGecko/Coinbase ≠ a CEX actually trading or accepting deposits of your coin.
**铁律：** 只看 ticker 没意义，每次都要核对项目+链+合约。CoinGecko/Coinbase 上有"价格页" ≠ CEX 真在交易或能充提你的币。

## 2. BigONE is the cash-out — not Binance/OKX/etc. / 变现走 BigONE——不是币安/欧易
Sell on **BigONE** (`https://big.one`), spot pair **PEARL/USDT** (`https://big.one/en/trade/PEARL-USDT`). On 2026-11-09 BigONE renamed the platform ticker from PRL to PEARL. The chain asset is still native PRL. Deposit only from the PEARL deposit screen, and only after the address starts with `prl1p`. A page that still says PRL, or a Binance / OKX / Gate / Bitget / MEXC "PRL" address, is a different project or no project = **permanent loss**.
在 **BigONE**（`https://big.one`）卖，现货交易对是 **PEARL/USDT**（`https://big.one/en/trade/PEARL-USDT`）。2026-11-09 BigONE 把平台代号从 PRL 改成了 PEARL。链上资产仍是原生 PRL。只从 PEARL 充值页充，并且地址以 `prl1p` 开头再转。页面上还写着 PRL，或币安 / 欧易 / Gate / Bitget / MEXC 的 “PRL” 地址 = 另一个项目或根本没有 = **永久丢币**。

If that deposit screen is paused, wait until it shows a `prl1p…` address. Do not send to a retired PRL deposit, and do not send to CoinEx or any other site until its own deposit screen shows `prl1p…` and a tiny test has credited.
充值页如果暂停，就等到它给出 `prl1p…` 地址。不要充到已经停用的 PRL 充值入口。CoinEx 或其他网站，也要等它自己的充值页给出 `prl1p…`，并且一笔小额测试已经入账，再转大额。

> ⚠️ BigONE is a **custodial exchange** — only park PRL there during "deposit → sell → withdraw", then move the USDT out immediately. Don't store balances on it. / BigONE 是**托管交易所**——只在"充→卖→提"期间短暂存放，卖完立刻把 USDT 提走，不要久放。

## 2.1 What you actually do / 实际要做的操作

Two different balances. Only the second one can be sold.
有两笔不同的余额。只有第二笔能拿去卖。

| Where / 在哪 | What it is / 是什么 | What you do / 怎么处理 |
|---|---|---|
| Kryptex `confirmed` / `unconfirmed` | Pool accounting. Not in your wallet until a payout txid exists | Nothing, if `confirmed` ≥ 1 PRL: the pool sends it within about an hour. If it is under 1 PRL, keep mining. See [02 §E](02-deployment-runbook.md) |
| `balancePrl` on pearltrack, or `getbalance` in the wallet | Coins you already hold | This is the cash-out |

```bash
curl -s "https://pearltrack.io/api/v1/address/prl1p<your-address>"
curl -s "https://pool.kryptex.com/prl/api/v1/miner/balance/prl1p<your-address>"
```

### Send from the wallet / 从钱包转出

The mining wallet can stay offline while hashing. It has to be online to sign a send. Use the same `oyster` start as [02 §B3](02-deployment-runbook.md), wait until it is synced, then in a second terminal:
挖矿时钱包可以关着。签名转账时必须开着。按 [02 §B3](02-deployment-runbook.md) 启动 `oyster`，等同步完，另开一个终端：

```bash
cd ~/pearl-wallet
./prlctl -u <rpc-user> -P '<rpc-pass>' -s localhost:44207 --notls --wallet getbalance
```

On BigONE, open the PEARL deposit screen (Pearl / pearlresearch.ai, not a PRL ticker and not an ERC-20). Copy the address only after you see it starts with `prl1p`. Then send a **test** (2 PRL is the amount used on 2026-06-09):
在 BigONE 打开 PEARL 充值页（Pearl / pearlresearch.ai，不是 PRL 代号，也不是 ERC-20）。看到地址以 `prl1p` 开头再复制。先转一笔**测试**（2026-06-09 用的是 2 PRL）：

```bash
./prlctl -u <rpc-user> -P '<rpc-pass>' -s localhost:44207 --notls --wallet \
  sendtoaddress "prl1p<exchange-deposit>" 2 0.0001
```

Pearl's `sendtoaddress` is `<address> <amount> <fee-rate>`: the third argument is a **required** fee rate in PRL per KB (`FeeRatePerKb` in `node/btcjson/walletsvrcmds.go`), not a comment as in Bitcoin's `btcwallet`. `0.0001` worked on 2026-10-13. Keep `--wallet`. The 2026-10-13 send also went through with `-s localhost:44207` and no `--wallet`, so that flag is not what fails a send.
Pearl 的 `sendtoaddress` 参数是 `<地址> <数量> <费率>`：第三个参数是**必填**的手续费率，单位 PRL/KB（`node/btcjson/walletsvrcmds.go` 里的 `FeeRatePerKb`），不是比特币 `btcwallet` 里的备注。2026-10-13 用 `0.0001` 成功。`--wallet` 照带。那天不带 `--wallet`、只写 `-s localhost:44207` 也转成功了，所以转账失败一般不是这个参数的原因。

`-13: Enter the wallet passphrase with walletpassphrase first` means the wallet is locked. `getbalance` works locked; signing a send does not. Unlock it for two minutes, send, then lock it again:
`-13: Enter the wallet passphrase with walletpassphrase first` 表示钱包已锁定。锁着能 `getbalance`，但不能签名转账。解锁两分钟，转出，再锁上：

```bash
# leading space: Ubuntu's default HISTCONTROL=ignoreboth keeps this line out of ~/.bash_history
 ./prlctl -u <rpc-user> -P '<rpc-pass>' -s localhost:44207 --notls --wallet \
  walletpassphrase '<the-passphrase-you-set-at-create>' 120
./prlctl -u <rpc-user> -P '<rpc-pass>' -s localhost:44207 --notls --wallet \
  sendtoaddress "prl1p<exchange-deposit>" <amount> 0.0001
./prlctl -u <rpc-user> -P '<rpc-pass>' -s localhost:44207 --notls --wallet walletlock
```

Type that passphrase yourself on the rig. Do not put it in this repo, in a script that gets committed, or in chat. It is the private passphrase from `--create`, not the RPC password and not the mnemonic. After the test credits, repeat `sendtoaddress` for the amount you want to sell and leave the dust. The June sends cost `0.0000155` and `0.0001945` PRL in chain fees.
口令在矿机上自己输入。不要写进本仓库、不要写进会被提交的脚本、不要贴进聊天。它是 `--create` 时设的私钥口令，不是 RPC 密码，也不是助记词。测试入账后，再 `sendtoaddress` 你准备卖的数量，零头留着。6 月那两笔链上费是 `0.0000155` 和 `0.0001945` PRL。

A successful send prints only the txid. On 2026-10-13, 30 PRL at fee rate `0.0001` confirmed in block 127154 and cost `0.0001252` PRL. Pearltrack showed 30.467 PRL leaving the mining address, about 0.467 more than was sent. That gap is most likely the wallet's change going to another address of the same wallet, which pearltrack does not count under the mining address. `getbalance` in the wallet is the number to check.
转账成功只会输出一个 txid。2026-10-13 那笔 30 PRL、费率 `0.0001`，进了第 127154 块，手续费 `0.0001252` PRL。pearltrack 显示挖矿地址转出 30.467 PRL，比实际转账多约 0.467。这多出的部分最可能是钱包找零，转到了同一个钱包的另一个地址，pearltrack 不会把它算在挖矿地址下。以钱包里的 `getbalance` 为准。

The 2026-06-09 deposit credited after **20 confirmations** (~20–40 min that day). On BigONE, read the PEARL deposit page again; do not assume the number is still 20.
2026-06-09 那笔是 **20 个确认**后入账（那天约 20–40 分钟）。在 BigONE 上再看一眼 PEARL 充值页，不要默认还是 20。

The official Pearl desktop wallet can do the same send. The CLI on this rig is `oyster` / `prlctl` 1.4.1 from release pearl-wallet-v2.0.5 (checked 2026-10-13). The June sends used CLI 1.0.2. An older CLI stops syncing at a hardfork and then shows a stale `getbalance`. Upgrade first, as in [02 §B1](02-deployment-runbook.md).
官方 Pearl 桌面钱包也能转。这台机器上的 CLI 是发行版 pearl-wallet-v2.0.5 里的 `oyster` / `prlctl` 1.4.1（2026-10-13 核对）。6 月那两笔用的是 CLI 1.0.2。旧版 CLI 会在硬分叉处停止同步，`getbalance` 显示的是过时数字。先按 [02 §B1](02-deployment-runbook.md) 升级。

### Sell and leave / 卖掉就走

1. Sell **PEARL/USDT with limit orders**, in more than one clip if the book is thin. The 2026-06-09 market sell filled about **0.52 USDT** against a higher quoted price. That fill's fee was 0.1%. Confirm the live fee on the BigONE ticket. The loss was the fill, not the fee.
   用**限价单**卖 PEARL/USDT。盘口薄就拆开。2026-06-09 的市价单成交约 **0.52 USDT**，低于当时标价，那笔手续费是 0.1%。下单前在 BigONE 订单页核对当时费率。少拿的是成交价，不是手续费。
2. Withdraw **USDT on TRC-20** to an exchange that actually holds your USDT (Binance credited TRC-20 USDT with no deposit fee that day). The measured withdrawal fee was **~0.08 USDT**. Confirm the live fee and the network name `TRC20` / `Tron` before you confirm.
   把 **USDT 走 TRC-20** 提到真正收你 USDT 的交易所（那天币安对 TRC-20 USDT 免充值费）。实测提现费 **约 0.08 USDT**。确认前核对当时的费用和网络名 `TRC20` / `Tron`。
3. BigONE is a custodial exchange. Do not leave a balance there after the USDT is out.
   BigONE 是托管交易所。USDT 提出去之后不要把余额留在上面。

A quoted PRL price (pearltrack showed about $1.45 on 2026-09-27; other tickers the same day were in a wide band) is not the fill you will get. Recompute take-home from the USDT that arrives.
标价（2026-09-27 pearltrack 大约 $1.45；同一天别的行情源差得很多）不是你的成交价。用到账的 USDT 复算到手。

## 3. Cash-out paths / 变现路径

**★ Preferred — BigONE CEX (no Ethereum gas) / 首选——BigONE（绕开以太坊 gas）:**
```text
native PRL (what you mined)
  → deposit to BigONE PEARL  (native L1 send — copy only a prl1p… address)
  → sell PEARL/USDT on the order book  (confirm the fee; public tables list 0.1%)
  → withdraw USDT via TRC-20 (Tron)  (read the live fee)
  → Binance credits TRC-20 USDT → done
```

**Alternative — bridge/OTC (only if BigONE is unusable) / 备选——过桥/OTC（仅当 BigONE 不可用时）:**
```text
native PRL
  → PearlBridge: lock PRL → mint WPRL (ERC-20 on Ethereum)
  → Uniswap V3/V4: sell WPRL → USDT/WETH (~1% pool fee + ETH gas + slippage)
  → or an OTC bot: sell PRL → USDC directly (lordofpearls 1.8% / pearl-otc 2%)
  → send USDT/USDC to a CEX (e.g. Binance) → fiat
```
The BigONE route wins on every axis that matters here: a **0.1%-class** spot fee against **1.8–2%** OTC, a **real order book** (vs OTC spread), **native deposit** (no bridge/mint), and **USDT-TRC20 out** (no Ethereum gas). Confirm the fee on the PEARL/USDT ticket before you rely on 0.1%. The bridge/OTC paths only matter if BigONE requires KYC you can't pass, the deposit screen has no `prl1p…` address, the book is too thin for your size, or you will not hold on a custodial exchange even for the sell.
BigONE 这条路在这几项上占优：现货费率是 **0.1% 这一档**，OTC 是 **1.8–2%**；**真实订单簿**（非 OTC 价差）；**原生直充**（不用过桥铸币）；**USDT 走 TRC-20**（绕开以太坊 gas）。下单前在 PEARL/USDT 页面核对费率，不要把 0.1% 当成不用看的数字。只有当 BigONE 要 KYC 你过不了、充值页没有 `prl1p…` 地址、深度不够你的卖量、或你连卖出期间也不接受托管时，才退回过桥/OTC。

## 4. Liquidity reality / 流动性现实
- Sell native PRL on **BigONE PEARL/USDT**. Do not reuse the old single-venue share (~`$75万`/24h ≈ 99.8%): other books exist, and depth changes daily. **WPRL** is the bridged Ethereum representation for DEX use, traded on **Uniswap**; the old WPRL snapshot was 24h volume ~`$5–47万`, pool depth ~`$13–29万`. / 原生 PRL 在 **BigONE 的 PEARL/USDT** 上卖。不要再用旧的单一市场占比（~`$75万`/24h ≈ 99.8%）：别的盘口也有，深度每天在变。**WPRL** 是过桥到以太坊供 DEX 用的封装币，在 **Uniswap** 上交易；旧快照是 24h 成交 ~`$5–47万`、池深 ~`$13–29万`。
- Network mints ~`$148万`/day of new PRL — **more than the entire daily trading volume** → structural sell pressure; the quoted `$0.758` is a fragile thin-book price. Selling in size = heavy slippage.
- 全网每天新挖 ~`$148万` PRL，**超过整个市场日成交量** → 结构性抛压；标价 `$0.758` 是脆弱薄盘价，放量卖滑点大。
- Bridges (PearlBridge / Pilcrow, "experimental") are prime hack targets — don't park large amounts in WPRL/on a bridge.
  桥（PearlBridge / Pilcrow，"实验性"）是黑客头号目标——别把大额长期留在 WPRL/桥上。

## 5. Cash-out routes compared / 变现通道对比

| Route / 通道 | Headline fee / 明示费率 | Settlement / 结算 | Min / 最低 | Model / 模式 | Extra / 额外成本 |
|---|---|---|---|---|---|
| **★ BigONE (CEX)** | **0.1%** maker/taker on public fee tables — confirm on the PEARL/USDT ticket | **USDT** (TRC-20) | read the deposit minimum | Order-book CEX (custodial) + **native Pearl deposit** (copy only a `prl1p…` address) | TRC-20 withdrawal: read the withdraw screen (≪ Ethereum gas) |
| **lordofpearls OTC** | **1.8%** | USDC on **Ethereum** | none stated | Telegram bot `@LOPOTCBOT` (custodial trust) | ETH withdrawal gas |
| **pearl-otc.com** | **2%** (PRL leg) | USDC on **Arbitrum** | **1,000 PRL** | P2P order book + on-chain **2-of-2 multisig escrow** (non-custodial) | Arbitrum gas (cents) |
| **PearlBridge → Uniswap** | bridge fee (in-app) + **1%** DEX | WPRL on Ethereum | — | bridge + DEX | **ETH gas ×2 ($5–20+)** + slippage |

**Verdict / 结论:**
- **BigONE wins on the same axes**: a `0.1%`-class fee is ~18× cheaper than the OTCs, it's a real order book (not an OTC spread), accepts a **native Pearl deposit** (no bridge/mint), and pays out **USDT on TRC-20**, sidestepping Ethereum gas. Confirm the live fee and that Binance still credits that TRC-20 deposit free. / **BigONE 在同样这几项上占优**：0.1% 这一档约为 OTC 的 1/18，真实订单簿、原生直充、USDT 走 TRC-20，绕开以太坊 gas。下单前核对当时费率，并确认币安对这条 TRC-20 充值仍然免手续费。
- Take-home @ ~$0.72, 0.1% fee, $1 withdrawal: 100 PRL → ~`$70.9` (BigONE, if the ticket is still 0.1% and withdrawal is ~$1) vs ~`$66.0` (lordofpearls); 200 PRL → ~`$142.9` vs ~`$133.0`. / 到手对比见第 7 节。
- ⚠️ BigONE is **custodial** — sell and withdraw promptly; never store balances. May require **KYC**; verify the deposit screen shows a `prl1p…` address and confirm the live TRC-20 USDT withdrawal fee before relying on it. / BigONE 是**托管**所——卖完即提、不久放；可能需 **KYC**；用前在充值页确认是 `prl1p…` 地址、并核对当时的 TRC-20 USDT 提现费。
- For the OTC fallbacks: the real cost is the **spread** (price on a thin book), not the 0.2% fee gap — always get a same-day quote. / OTC 备选的真正成本是**成交价差**，不是那 0.2%——务必拿当天报价。
- ⚠️ All four are unofficial third parties; this repo does not vouch for their safety. / 四家全是非官方第三方，本仓库不为其安全背书。

### 5.1 Real cash-out log (2026-06-09) / 实测案例 — 首次真实变现

A full end-to-end run, measured (not estimated). Native PRL mined on the rig → CEX `prl1p…` deposit → Binance. Repeat that shape on **BigONE**. The confirmation count, 0.1% fill, and ~0.08 USDT withdrawal below are that day's readings, not a BigONE fee card.
一次完整实跑的**实测**数据（非估算）。矿机挖的原生 PRL → CEX 的 `prl1p…` 充值 → 币安。在 **BigONE** 上按同样的步骤再做。下面的确认数、0.1% 成交和约 0.08 USDT 提现费是当天的读数，不是 BigONE 的费率表。

| Step / 步骤 | Measured / 实测 |
|---|---|
| Sent native PRL → exchange `prl1p…` deposit | 2 PRL test then 44 PRL; on-chain fee `0.0000155` + `0.0001945` PRL (negligible); 0 deposit fee; credited after **20 confs** (~20–40 min) / 先试 2 个再发 44 个；链上费极小；充值零费；20 确认后到账 |
| Sold on the order book | ~46 PRL @ **~0.52 USDT/PRL avg**, 0.1% trade fee / 订单簿卖出，均价约 0.52 |
| Withdraw USDT → Binance (TRC-20) | fee **~0.08 USDT**, credited free on Binance / TRC-20 提现费仅约 0.08，币安免费入账 |
| **Net landed / 净到手** | **23.82 USDT** from the PRL |

**Lessons / 经验:**
- **Fee wear was tiny (~0.4%)** — 0.1% trade + ~0.08 USDT withdrawal that day. TRC-20 withdrawal was ~`0.08 USDT`, not the ~`$1` first assumed. Read BigONE's withdraw screen before the next one. / **费用磨损仅 ~0.4%**——当天是 0.1% 交易费加约 0.08 USDT 提现。TRC-20 提现费远低于预想。下一笔先看 BigONE 提现页。
- **The real value gap was the FILL PRICE**: `0.52` realized vs the `~0.68` WPRL/DEX reference — a thin-book market sell ate the bid down. The cost was *price impact, not fees.* / **真正少拿的是成交价**（0.52 vs 参考 0.68），薄盘市价卖把买盘吃穿了——代价是**价格冲击，不是手续费**。
- Even at `0.52`, this small batch still beat bridge→DEX (where `0.68 × 46 ≈ $31` would be gutted by `$10–20` Ethereum gas → ~`$11–21`). For small sizes, **low fees beat a higher headline price.** / 即便 0.52，这点量仍胜过过桥→DEX（标价 0.68 但被以太坊 gas 吃掉）——小额下"费低"压倒"价高"。
- **Next time:** sell with patient **limit orders in smaller chunks** (don't market-dump a thin book). The June note to wait for 100–200 PRL was about amortizing a fee that, once measured, was ~0.08 USDT — see §2.1 and §7. / **下次**：挂限价、分批卖，别市价砸薄盘。6 月写的“攒到 100–200 再卖”是为了摊一笔后来实测只有 ~0.08 USDT 的费用——见 §2.1 和 §7。

## 6. Ethereum gas — how withdrawal cost is computed / 提现 gas 怎么算
```
fee(ETH) = gasUsed × gasPrice(gwei) ÷ 1e9
fee(USD) = fee(ETH) × ETH_price
```
- **gasUsed** (fixed per op): ETH transfer 21,000; **USDC (ERC-20) transfer ~60,000**; Uniswap swap ~120,000–200,000.
- **gasPrice** (gwei): network base fee + tip; swings 5→100+ gwei with congestion — the biggest variable.
- Example: `60,000 × 15 gwei ÷ 1e9 = 0.0009 ETH × $3,000 ≈ $2.7` (≈ `$1.4` quiet / `$5.4` busy).

Why this route is pricey: lordofpearls settles USDC on **Ethereum mainnet** (the expensive chain). pearl-otc uses **Arbitrum (L2)** where the same transfer is ~`$0.05–0.5`. And to fully land on Binance you may pay gas **twice** (receive USDC, then forward it) → ~`$4–12` fixed on mainnet.
为什么这条路贵：lordofpearls 在**以太坊主网**结算（最贵的链）；pearl-otc 走 **Arbitrum(L2)**，同样转账只 ~`$0.05–0.5`。完整到币安主网上可能付**两次** gas（收 USDC + 再转出）→ 主网约 ~`$4–12` 固定成本。

Check live gas before acting: `etherscan.io/gastracker`. / 操作前查实时 gas。

## 7. How much to accumulate before it's worth it / 攒够多少再提才划算
Fixed costs (gas) don't scale with amount, so cash out in batches where **fixed cost ≤ ~2–3% of the batch**. (PRL ≈ $0.75; gas varies.)
固定成本（gas）不随金额变，所以批量提现，让**固定成本 ≤ 这一笔的 ~2–3%**。（PRL≈$0.75，gas 浮动。）

| Route / 通道 | Fixed cost / 固定成本 | Worthwhile batch / 划算批量 | ≈ PRL | @7–8 PRL/day |
|---|---|---|---|---|
| **★ BigONE (0.1% class + TRC-20)** | read the live fee; June reading was **~0.08 USDT** | a test, then the rest | whatever is already in the wallet | not fee-bound at that June fee |
| lordofpearls (1.8% + ETH gas) | ~$2–6 (×2 to forward) | ≥ $150–250 | ~200–330 PRL | ~1 month |
| pearl-otc (2% + Arbitrum) | ~$0.1–0.5 (negligible) | min-bound | **≥1,000 PRL** | ~4–5 months |
| bridge → Uniswap | ~$10–30 + slippage | ≥ $500–1,000 | ~700–1,300 PRL | 3–5 months |

**Trade-off / 权衡:** the TRC-20 fee measured in June was ~0.08 USDT, so waiting to "accumulate a week's mining" is not what makes the BigONE path worth it, unless the live withdrawal fee is much higher. Sell coins that are already in the wallet when you want them sold. Still use a **limit order**. The 7–8 PRL/day column above is the May 2026 RTX 3090 / AlphaPool case.
**权衡：** 6 月实测的 TRC-20 费用大约 0.08 USDT，所以不必再为了摊薄手续费而攒满一周，除非 BigONE 当时的提现费高很多。钱包里已经有的币，想卖就可以卖。仍然用**限价单**。上面每天 7–8 PRL 那一列是 2026 年 5 月 RTX 3090 / AlphaPool 的情况。

## 8. Safety checklist / 安全清单
- ❌ Never send native PRL to a Binance/OKX/Gate/Bitget/MEXC "PRL" address — that is a different asset or no deposit = loss. On BigONE, and on any other site, send only after the deposit address shown is `prl1p…`. / 绝不把原生 PRL 充到币安/欧易/Gate/Bitget/MEXC 的 “PRL” 地址——那是别的资产或根本充不进去 = 丢币。BigONE 以及其他任何网站，都要等充值地址显示为 `prl1p…` 再转。
- ❌ Never enter your seed/mnemonic into any website, bot, extension, or chat. Bridges/DEX only need wallet *connect + sign*. / 绝不把助记词输入任何网站/机器人/插件/聊天；桥和 DEX 只需钱包"连接+签名"。
- ✅ Verify the bridge URL and WPRL contract address against Pearl's official channels (ticker collision + phishing are rampant). / 逐字核对桥地址与 WPRL 合约（同名币+钓鱼泛滥）。
- ✅ Test the whole path with a tiny amount first; recompute real take-home from the actual USDC received, not the quoted price. / 先用小额跑通整条链路；用实际收到的 USDC 复算真实到手，别用标价。
- ✅ To manage native PRL with a GUI, use the **official Pearl desktop wallet**, not a generic multi-chain wallet (which can't derive `prl1p…` addresses). The CLI on this rig is `oyster` / `prlctl` 1.4.1. / 想用图形界面管原生 PRL，用**官方 Pearl 桌面钱包**，别用通用多链钱包（它推导不出 `prl1p…` 地址）。这台机器上的 CLI 是 `oyster` / `prlctl` 1.4.1。

---

References / 参考: big.one/en/trade/PEARL-USDT · coingecko.com/en/coins/pearl-2 · hashrate.no/coins/PRL · coingecko.com/en/coins/wrapped-pearl · pearlbridge.xyz · otc.lordofpearls.xyz · pearl-otc.com · explorer.pearlresearch.ai
