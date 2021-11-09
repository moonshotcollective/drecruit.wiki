```
PORT=5000
COOKIE_NAME=drecruit-session
COOKIE_KEY=5d8400bb232c1e7f38feadcac54e04aba5cd123b2047c2fdc3a1496d144fff89
DID_KEY=d13c018fd5c4d336f67b986d88f98baced3e071e2faedc58e7e1373b2c638cb6
CONTRACT_ADDRESS=
RPC_URL=
DB_URL=
```
- `PORT` This variable is the port you want to run the server on.
- `DB_URL` This variable can be any mongoDB server URL. You can spin up a local server or get a free one from (Atlas)[https://www.mongodb.com/cloud/atlas/register]
- `COOKIE_NAME` This variable should be the name of the session cookie.
- `COOKIE_KEY` This variable should be a 32-byte seed encoded in hex format.
```js
const crypto = require('crypto')
console.log(toString(crypto.randomBytes(32), 'base16'))
```
- `DID_KEY` This variable should be a 32-byte seed encoded in hex format.
- `CONTRACT_ADDRESS` This variable should be the address of your local network contract or the address you deployed the contract to (e.g. `0x50C6edc0d4204c8e8Af47Cc0773D3B16E8723e43` on Mumbai Testnet)
- `RPC_URL` This variable should be the URL of your local node or the network RPC you want to connect to (e.g. `https://rpc-mumbai.maticvigil.com` for Mumbai testnet)