# Documentation of the clamd client
collected from various issues and posts on [bitcointalk](https://bitcointalk.org/index.php?topic=623147):

## commands
The list of commands can be shown with running `clamd help`.

And `clamd help <command>` will give you help on the command.

## Configuration file
Some parameters can only be set in `clam.conf` or as execution flags. Minimal documentation on execution flags (and thus `clam.conf` entries is available by running `clamd --help`. Noteable parameters include:

### stakenotify
Run a command whenever the client stakes a new block: `stakenotify=<cmd>`
* %r in cmd is replaced by the block reward
* %a in cmd is replaced by the address which staked
* %t in cmd is replaced by the total amount staked by this wallet, and
* %s in cmd is replaced by the total amount staked by the address which just staked

### clamspeech
Set `clamspeech=off` to turn off random clamspeech quotes in outgoing transactions. This makes transactions a bit smaller.

### clamstake
Set `clamstake=off` to turn off random clamspeech quotes when staking.