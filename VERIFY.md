# Verify it yourself

RPC: `https://rpc.mainnet.chain.robinhood.com` · Explorer: https://robinhoodchain.blockscout.com

| What | Address |
|---|---|
| Job board | `0x77D33320f782Be4D84c7931F102D99228Beff5C4` |
| $ZENI | `0x6354a37799e96ed6CCaeCfFbE1c100FA7F30cec8` |
| ERC-8004 registry | `0x8004A169FB4a3325136EB29fA0ceB6D2e539a432` |
| Decision-log anchor | `0xb5D0a8879eE88Ac10B6B7386F70e89bea5a8E344` |

Recount the paid jobs: read the `Paid` events (topic0 `0x59e5c638e8e7ab669e805847b18203cf00e4ab4d0688c3da8e486aba4cc4fed2`) of the job board from block 101355391, and compare with `/payouts.json`.

Check one payment:

```
curl -s "https://tokyofuturo-syndicates.gate-server.workers.dev/payouts.json?job=15724"
```

Check that the contracts exist:

```
curl -s https://rpc.mainnet.chain.robinhood.com -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_getCode","params":["0x77D33320f782Be4D84c7931F102D99228Beff5C4","latest"]}'
```
