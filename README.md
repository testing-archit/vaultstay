# VaultStay

Peer-to-peer rental escrow on Ethereum. A tenant's rent and deposit sit in a smart contract and are released only when the landlord and tenant both confirm the stay is over. If they disagree, either can raise a dispute.

## How it works

The `VaultStayEscrow` contract runs each rental through a state machine:

```
Created ──fund──> Funded ──activate──> Active ──both confirm──> Completed
   │                 │                    │
   └──cancel─────────┴──> Cancelled       └──raiseDispute──> Disputed ──resolve──> Completed
```

- **Pull payments.** Funds are never pushed. Each party calls `withdraw`, which closes off reentrancy and gas-griefing attacks. `contracts/Attack.sol` is the reentrancy test harness.
- **Timeout escape hatch.** `autoResolveTimeout` settles a rental if one party disappears for 7 days after the end date.
- **ETH or ERC-20.** Rentals can be priced in native ETH or a token.
- OpenZeppelin `ReentrancyGuard` and `Ownable`.

## Stack

| Layer | What |
|---|---|
| Contract | Solidity, Hardhat (`hardhat.config.ts`), deployed to Sepolia |
| Frontend | React 19, Vite, wagmi + viem, Tailwind |
| Metadata | Supabase for listing details, IPFS (Pinata) for images |
| Assistant | Gemini for semantic search and listing descriptions |

## Run it

```bash
cp .env.example .env                    # contract deploy keys
cd frontend
cp .env.example .env                    # RPC, WalletConnect, Supabase, Pinata
npm install
npm run dev
```

Set `VITE_USE_SEPOLIA=false` to point the frontend at a local Hardhat node.

## Docs

- [PROJECT_REPORT.md](PROJECT_REPORT.md): contract function reference and frontend architecture
- [IMPLEMENTATION_DEMO.md](IMPLEMENTATION_DEMO.md): Sepolia walkthrough
- [THEORY.md](THEORY.md): design rationale
