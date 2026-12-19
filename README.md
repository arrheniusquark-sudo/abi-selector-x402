# abi-selector-x402

ABI selector / error decoder for AI agents. Pay per request with USDC on Base via the x402 protocol — no API key, no account.

- **Live:** https://abi-selector-x402.arrheniusquark.workers.dev/
- **Price:** 0.03 USDC per request
- **Network:** Base (eip155:8453)
- **Asset:** USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`
- **Payee:** `0xC52A58dd1b94c5d66347ab57760B493bE8598310`

## Routes

| Route | Description |
|---|---|
| `POST /selector` | Decode a 4-byte function selector to its ABI signature |
| `POST /error` | Decode a custom error selector / revert data |

## Usage

An unpaid request returns `402 Payment Required` with x402 payment requirements. Sign the USDC payment and retry the same request with the `X-PAYMENT` header; the paid retry returns the decoded result.

```bash
curl -i -X POST https://abi-selector-x402.arrheniusquark.workers.dev/selector \
  -H 'Content-Type: application/json' \
  -d '{"selector":"0xa9059cbb"}'
# -> 402 with payment requirements; pay 0.03 USDC on Base and retry with X-PAYMENT
```

See [SKILL.md](SKILL.md) for agent usage details. Companion service: [evm-decoder-x402](https://github.com/arrheniusquark-sudo/evm-decoder-x402).
