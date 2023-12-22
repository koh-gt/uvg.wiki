Adding a coin is free-of-charge and can be done manually.

## See [Supported coins](https://github.com/koh-gt/uvg/wiki/Supported-coins)

### 1. Go to chainparams.cpp and find pubkey address version and secret key address version.
### 2. Fork `uvg` and add these lines to [`base58prefix.txt`](https://github.com/koh-gt/uvg/blob/main/base58prefix.txt).
```
TICKER,Name,BASE58_PREFIX,PUBKEY_ADDRESS,SECRET_KEY
```
For example
```
LTC,Litecoin,L,48,176
```
### 3. Pull request to uvg to add your coin into the next release. See [Releases](https://github.com/koh-gt/uvg/releases)

TODO - Add graphics to show step by step sequence