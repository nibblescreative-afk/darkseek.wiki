You do not have to take our word for it. Everything about money can be checked from a public Solana RPC with one command, and every release can be checked against its source.

## Before launch

Nothing is deployed yet. When the program goes live, [deployments.md](https://github.com/nibblescreative-afk/darkseek/blob/main/docs/deployments.md) will list the program, the USDC mint and the $DS mint. Any other address is not DarkSeek.

## One command

```sh
git clone https://github.com/nibblescreative-afk/darkseek && cd darkseek
npm ci
npm run verify -- all --cluster devnet --program <program id> --usdc-mint <mint> --ds-mint <mint>
```

It checks:

- the program's settings against the white paper;
- the $DS mint: fixed supply, no mint authority, no freeze authority;
- solvency: custody covers every balance the program owes;
- the program hash against the release.

## Releases

Each [release](https://github.com/nibblescreative-afk/darkseek/releases) is built with `solana-verify` from a tagged commit and publishes the program hash, `SHA256SUMS` and build provenance. Releases are immutable once published. `scripts/verify-release.sh <tag>` checks the files you downloaded.

More: [docs/verify.md](https://github.com/nibblescreative-afk/darkseek/blob/main/docs/verify.md).
