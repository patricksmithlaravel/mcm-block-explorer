# Mochimo block explorer

A block explorer for the [Mochimo](https://mochimo.org/) mainnet in one HTML file. It has no backend and no build step: the page asks the public Mochimo API for everything it shows.

**[Open the explorer at www.mcmbx.com](https://www.mcmbx.com/)**

![The home page, with block height, average block time, difficulty and the latest blocks, each with its haiku](assets/home.png)

## What you can look up

- **Network:** block height, average block time, difficulty, pending transactions and the latest transfers. The page checks for a new block every 10 seconds.
- **Blocks:** hash, parent, size, miner reward, fee, Merkle root and transfers. Neogenesis blocks and pseudo-blocks are labelled.
- **Transactions:** sender, recipients, memos, amount and fee, plus the WOTS+ key that was spent and the one that replaces it. Pending transactions work too.
- **Addresses:** balance and history, from a Base58 address or a 20-byte hex tag.

Every mined Mochimo block carries a haiku decoded from its proof-of-work nonce, and the explorer shows it.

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

## Known limit

Address history is slow. The public node scans the chain for each request instead of using an index, so the first page can take 20 to 40 seconds.
