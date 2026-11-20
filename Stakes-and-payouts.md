Amounts in USDC. The game runs with play money until launch; these are the numbers the program uses.

## Rooms

| | Casual | Pro |
|---|---:|---:|
| Hider stake (8 seats) | 0.50 | 2.50 |
| Seeker stake (2 seats) | 1.50 | 7.50 |
| Room total | 7.00 | 35.00 |
| Fee, 10% | 0.70 | 3.50 |

Your stake leaves your vault when you take a seat. Leave before the round starts and you get all of it back. When the round starts, 10% of every seat is taken as the fee, so a casual Hider plays for a net stake of 0.45 and a casual Seeker for 1.35.

## Who gets paid

1. Each Seeker keeps the net stake of every Hider they caught, win or lose.
2. Seekers win only if every Hider is caught. Then each Seeker also gets their own net stake back.
3. Otherwise the Hiders win: survivors get their own net stake back and split both Seekers' net stakes evenly.

A casual room where the Hiders win with 4 of 8 left: each survivor gets 1.125 (up 0.625), and a Seeker who caught 3 gets 1.35 (down 0.15).

## Where the fee goes

| Share of the fee | Of every stake | Goes to |
|---:|---:|---|
| 10% | 1% | players who stake $DS, paid in USDC |
| 20% | 2% | players who lost money that round, paid in $DS |
| 20% | 2% | buying $DS and burning it |
| 50% | 5% | the treasury: servers, network fees, development, audits |

The program splits the fee by these fixed shares when the round starts, and the treasury can never reach the other three.

Every rule, with worked examples: the [white paper](https://github.com/nibblescreative-afk/darkseek/blob/main/docs/WHITEPAPER.md).
