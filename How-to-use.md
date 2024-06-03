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

For reference, take the `conf-release/app.json` configuration file as starting point. Then, edit all the occurrences of `jumpPeerPublicKey` and `serverPublicKey` to match the _OpenOdin server_ to be connected to (`fca19fbff90906a871af91916814c3b04774ee88f82eb3818059bd5fa48dd446` in the example).  
Place the `app.json` configuration in the `./dist` directory:
```sh
cp ./conf-release/app.json ./dist/.
```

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

### Build for Firefox
```sh
npm run build-firefox
```

### Build for Chrome
```sh
npm run build-chrome
```

### Load

In Chrome, **browse to** _chrome://extensions/_ or access the settings, go to _Extensions_ and select _Manage Extensions_.  

![01_manage-extensions](https://github.com/OpenOdin/openodin/assets/697226/fd13e998-d3e1-45ec-884d-774a8d7ceebf)


Make sure _Developer mode_ is **active**.  

![02_developer-mode](https://github.com/OpenOdin/openodin/assets/697226/8169a51b-88f4-45cb-8ad3-e9a26a5a3a2b)



**Click** the _Load unpacked_ button and browse to the _DataWallet_ build, located in the `./dist` directory. Then **press** _Select folder_ button to confirm.

![03_load-unpacked](https://github.com/OpenOdin/openodin/assets/697226/76a7b77e-5e97-45d4-9620-588116f03218)


The extension should be loaded now.  
Enter extension _Details_ by clicking on the button from the _Extensions_ window, then toggle the _Pin to toolbar_ option for easier access to the _DataWallet_.

![04_pin-to-toolbar](https://github.com/OpenOdin/openodin/assets/697226/cbb5fafd-ecf5-4138-8f57-b915341021cc)



Alternatively, access the extension from the browser toolbar by clicking the puzzle icon. Clicking the **pin** icon adds the extension to the toolbar.

![05_pin-extension](https://github.com/OpenOdin/openodin/assets/697226/1c7b7fc7-2321-4865-819a-d64ee227c0b7)
