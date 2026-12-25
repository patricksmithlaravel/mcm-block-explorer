# Mochimo block explorer

A block explorer for the [Mochimo](https://mochimo.org/) mainnet in one HTML file. It has no backend and no build step: the page asks the public Mochimo API for everything it shows.

**[Open the explorer at www.mcmbx.com](https://www.mcmbx.com/)**

![The home page, with block height, average block time, block reward, staked MCM, the latest blocks with their haiku and the latest stakes](assets/home.png)

## What you can look up

- **Network:** block height, average block time, the block reward, how much is staked, and the latest stakes. The page checks for a new block every 10 seconds and shows pending transactions when there are any.
- **Blocks:** the reward and how stakers and validators share it (or the miner, before proof of stake), hash, parent, size, Merkle root and transactions. Neogenesis, pseudo- and placeholder blocks are labelled.
- **Transactions:** sender, recipients, memos, amount, change and fee, plus the WOTS+ key that was spent and the one that replaces it. Stakes show how long they are locked. Pending transactions work too.
- **Addresses:** spendable, staked and total balance, and the history, from a Base58 address or a 20-byte hex tag.
- **Staking:** totals, the lock tiers and every stake so far.
- **Rich list:** addresses by spendable balance.

Mochimo blocks carry a haiku in their nonce, and the explorer shows it.

![Block 1,213,000 with its details and its haiku](assets/block.png)

## Shortcuts

| Key | Action |
|---|---|
| `/` | Jump to search |
| `Esc` | Leave search |
| `←` `→` | Previous or next block, on a block page |

## Run it yourself

```bash
git clone https://github.com/patricksmithlaravel/mcm-block-explorer.git
cd mcm-block-explorer
python3 -m http.server 8000
```

Then open <http://localhost:8000>. The data comes from `https://api.mochimo.org`. To use another Mochimo Mesh API server, change `API` near the top of the script in [`index.html`](index.html).

## Known limits

- **Old blocks:** the public nodes keep blocks from #657,152 (February 2025) on, with a gap in August and September 2025.
- **All transactions:** the node can't list the newest transactions of the whole chain, only those of one address. The home page shows the ones in the latest 16 blocks.
- **Link previews:** every link previews the same way, because pages are addressed after the `#`, which servers never see.
