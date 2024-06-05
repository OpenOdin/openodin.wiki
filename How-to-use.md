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
The _DataWallet_ extensions for Firefox and Chrome are yet to be submitted to the Firefox Browser Add-ons and Chrome Web Store. For now, the extension works in development mode only.  
Check the [Releases](https://github.com/OpenOdin/datawallet/releases) page for ready-to-go packages. Otherwise, build it from source code as follows.

### Build
```sh
git clone https://github.com/OpenOdin/datawallet.git
cd datawallet
npm i
```

#### Build for Firefox
```sh
npm run build-firefox
```

#### Build for Chrome
```sh
npm run build-chrome
```

### Load
Check the [Releases](https://github.com/OpenOdin/datawallet/releases) page for ready-to-go packages for both Firefox and Chrome.

#### Firefox

Either build the extension following the _Build for Firefox_ instructions above, or download and extract the latest version from the [Releases](https://github.com/OpenOdin/datawallet/releases) page: [https://github.com/OpenOdin/datawallet/releases/download/0.3.0/datawallet-firefox.zip](https://github.com/OpenOdin/datawallet/releases/download/0.3.0/datawallet-firefox.zip).

In Firefox, **browse to** _about:addons_ or access the **settings**, then select _Add-ons and themes_.  

![01_addons](https://github.com/OpenOdin/openodin/assets/697226/b026462a-885b-4ef2-bda0-ae4950af197b)

**Click** the gear icon and select _Debug Add-ons_. 

![03_debug-addons](https://github.com/OpenOdin/openodin/assets/697226/cdc19a62-e322-4e46-bd31-8085b8379bfe)

A new window will load with a list of _Temporary Extensions_.  
**Click** the _Load Temporary Add-on_ button, then **browse to** the _DataWallet_ build, located in the `./dist` directory, or point to where the downloaded `datawallet-firefox.zip` was extracted to.  
**Select** the _manifest.json_ file, then **press** the _Open_ button to confirm.

![03_load-temporary-addon](https://github.com/OpenOdin/openodin/assets/697226/9c6c57ff-a1a5-4c3d-9dd7-cc27d104802c)

Go back to the _Add-ons Manager_ window by switching back to the previously open tab or clicking the puzzle piece icon directly from the browser toolbar.  
From the left side menu, select the _Extensions_ then click the _DataWallet_ to expand its options.  

![03_datawallet-details](https://github.com/OpenOdin/openodin/assets/697226/353e63e0-2a29-4e67-aa5a-c4a0b462227a)

Make sure to **allow access** for proper functioning of the extension, when applicable.

The extension should now be accessible from the puzzle piece icon directly located in the browser toolbar.  
**Pin to toolbar** for easier access from there on.

![04_pin-to-toolbar-firefox](https://github.com/OpenOdin/openodin/assets/697226/5edd77d2-625c-4d86-96b9-ac8049248224)




#### Chrome

Either build the extension following the _Build for Chrome_ instructions above, or download and extract the latest version from the [Releases](https://github.com/OpenOdin/datawallet/releases) page: [https://github.com/OpenOdin/datawallet/releases/download/0.3.0/datawallet-chrome.zip](https://github.com/OpenOdin/datawallet/releases/download/0.3.0/datawallet-chrome.zip).

In Chrome, **browse to** _chrome://extensions/_ or access the settings, go to _Extensions_ and select _Manage Extensions_.  

![01_manage-extensions](https://github.com/OpenOdin/openodin/assets/697226/fd13e998-d3e1-45ec-884d-774a8d7ceebf)


Make sure _Developer mode_ is **active**.  

![02_developer-mode](https://github.com/OpenOdin/openodin/assets/697226/8169a51b-88f4-45cb-8ad3-e9a26a5a3a2b)



**Click** the _Load unpacked_ button and browse to the _DataWallet_ build, located in the `./dist` directory  or point to where the downloaded `datawallet-chrome.zip` was extracted to.  
Then **press** _Select folder_ button to confirm.

![03_load-unpacked](https://github.com/OpenOdin/openodin/assets/697226/76a7b77e-5e97-45d4-9620-588116f03218)


The extension should be loaded now.  
Enter extension _Details_ by clicking on the button from the _Extensions_ window, then toggle the _Pin to toolbar_ option for easier access to the _DataWallet_.

![04_pin-to-toolbar](https://github.com/OpenOdin/openodin/assets/697226/cbb5fafd-ecf5-4138-8f57-b915341021cc)



Alternatively, access the extension from the browser toolbar by clicking the puzzle piece icon. Clicking the **pin** icon adds the extension to the toolbar.

![05_pin-extension](https://github.com/OpenOdin/openodin/assets/697226/1c7b7fc7-2321-4865-819a-d64ee227c0b7)
