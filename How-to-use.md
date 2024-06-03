This is a step-by-step guide on how to build and run _OpenOdin_ server and _webchat_ locally, as well as how to build and load the _Data Wallet_ extension in developer mode directly in your browser.

## How to build and run OpenOdin server

### Build and run
```sh
git clone https://github.com/OpenOdin/server
cd server
npm i
npm run keygen
npm run server
```

### Server information
Take note of the public server key for later use by reading the console output after running the server. In the following example, the public server key is `fca19fbff90906a871af91916814c3b04774ee88f82eb3818059bd5fa48dd446`:
```
[...]
2024-06-03T13:51:56 [ℹ INFO ] Initializing...
2024-06-03T13:51:57 [ℹ INFO ] PublicKey: fca19fbff90906a871af91916814c3b04774ee88f82eb3818059bd5fa48dd446
2024-06-03T13:51:58 [✓ ACED ] Connected to storage
```

Alternatively, read the value of the `publicKey` in _keyfile.json_.
```sh
grep "publicKey" keyfile.json
```

Example output:
```
        "publicKey": "fca19fbff90906a871af91916814c3b04774ee88f82eb3818059bd5fa48dd446",
```


## How to build and run OpenOdin webchat
```sh
git clone https://github.com/OpenOdin/webchat.git
cd webchat
npm i
npm run release
```

As starting reference, take the `conf-release/app.json` configuration file. Then, edit all the occurrences of `jumpPeerPublicKey` and `serverPublicKey` to match the _OpenOdin server_ to be connected to (`fca19fbff90906a871af91916814c3b04774ee88f82eb3818059bd5fa48dd446` in the example`).  
Application files are placed in the `./dist` directory.  
Place an applicable `app.json` file into `./dist` before continuing.

After setting up the initial configuration, start the local server:  
```sh
./serve.sh
```

Browse to `http://localhost:8000`, replacing `localhost` with your own address, if applicable.


## How to build and load OpenOdin Data Wallet browser extension

```sh
git clone https://github.com/OpenOdin/datawallet.git
cd datawallet
npm i
```

### Firefox
```sh
npm run build-firefox
```

### Chrome
```sh
npm run build-chrome
```