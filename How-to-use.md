This is a step-by-step guide on how to build and run _OpenOdin_ server and _webchat_ locally, as well as how to build and load the _Data Wallet_ extension in developer mode directly in your browser.

## How to build and run OpenOdin server

## How to build and run OpenOdin webchat
```sh
git clone https://github.com/OpenOdin/webchat.git
cd webchat
npm i
npm run release
```

The application files are placed in the `./dist` directory.  Place an applicable `app.json` file into `./dist`. Then start the local server:  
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