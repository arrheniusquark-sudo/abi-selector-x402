---
name: abi-selector-x402
description: Decode EVM ABI function selectors and custom error selectors/revert data for AI agents. Pay per request via x402 (0.03 USDC on Base), no API key.
---

# abi-selector-x402

- **Live URL:** https://abi-selector-x402.arrheniusquark.workers.dev/
- **Price:** 0.03 USDC per request
- **Network:** Base (eip155:8453)
- **Asset:** USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`
- **Payee:** `0xC52A58dd1b94c5d66347ab57760B493bE8598310`
- **Protocol:** x402 (HTTP 402 Payment Required)

## Routes

- `POST /selector` — decode a 4-byte function selector to its ABI signature.
- `POST /error` — decode a custom error selector / revert data.

## Usage

1. Send the request unpaid. The service replies `402 Payment Required` with x402 payment requirements (price, network, asset, payee).
2. Sign the USDC payment authorization for Base and retry the identical request with the `X-PAYMENT` header.
3. The paid retry returns the decoded result as JSON.

```bash
# 1) Unpaid -> 402 with payment requirements
curl -i -X POST https://abi-selector-x402.arrheniusquark.workers.dev/selector \
  -H 'Content-Type: application/json' \
  -d '{"selector":"0xa9059cbb"}'

# 2) Paid retry (X-PAYMENT = signed x402 payment payload)
curl -X POST https://abi-selector-x402.arrheniusquark.workers.dev/selector \
  -H 'Content-Type: application/json' \
  -H 'X-PAYMENT: <signed-payment-payload>' \
  -d '{"selector":"0xa9059cbb"}'
```
