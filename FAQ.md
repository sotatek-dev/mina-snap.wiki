Here are some frequently asked questions about MinaPortal and its usage:
### What are MetaMask Snaps?
MetaMask Snaps is a system that enables the expansion of MetaMask capabilities through isolated programs called snaps.
### What is MinaPortal?
MinaPortal is a demo project designed to allow users to interact with the Mina protocol using the `mina-portal snap` implementation of MetaMask Snaps.  

### What is the mina-portal snap
The `mina-portal snap` is a snap which allows [MetaMask](https://metamask.io/) users to interact with the Mina Protocol.

### How to install the snap?
The zkApp will have a connect button that calls the 'wallet_requestSnaps' method. Once the user clicks the button,  an install prompt appears on Metamask. This is how the method gets triggered.
```javascript
 ethereum.request({ 
   method: 'wallet_requestSnaps', 
   params: { “npm:mina-portal": { version: `^${version}` } } 
})
```
The user will need to accept all permissions that the snap requires and then the MinaPortal will be available.

### How to use the MinaPortal’s features?
To use MinaPortal’s features, call the 'wallet_invokeSnap' method with the following parameters. Replace the ‘snapMethodName’ with the methods [here](https://www.npmjs.com/package/mina-portal).
```javascript
ethereum.request({ 
   method: 'wallet_invokeSnap', 
   params: { 
      snapId: “npm:mina-portal”, 
      request: { method: `${snapMethodName}`, }, 
   }, 
})
```
### What does the mina-portal snap do?
You can find all these `mina-portal snap` features in the ‘Methods’ section of the package [here](https://www.npmjs.com/package/mina-portal). (Take note that you can only send zkApp transactions on the Berkeley testnet at the moment)

Click on the picture below to watch a demo video showing how a user can switch networks and send tokens.

[<img src="https://img.youtube.com/vi/Rs0beJZlRWQ/hqdefault.jpg" width="300" height="150"
/>](https://www.youtube.com/embed/Rs0beJZlRWQ)

### What does the mina-portal snap not do?
This `mina-portal snap` does not store your private keys on any servers. All your keys are derived and managed in the Metamask extension.

### What is the Mina Mainnet?
This is the live Mina blockchain. The MinaPortal can connect to this network and send Mina tokens to other accounts. This network does not currently support zkApps.

### What is the Mina Berkeley testnet ?
This is the test Mina blockchain which supports zkApps. 

### What is a zkApp?
[zkApps](https://docs.minaprotocol.com/zkapps) (zero knowledge apps) are Mina Protocol smart contracts powered by zero knowledge proofs, specifically using zk-SNARKs. zkApps generate proofs on the client which are then verified on-chain. This allows for private computation and state that can be either private or public.

### How do I connect the MinaPortal to MetaMask
Go to https://minaportal.sotatek.works/ in your chrome browser and click the "Connect To MetaMask" button. 

Click on the picture below to watch a demo video showing how a user can connect the MinaPortal to MetaMask.

[<img src="https://img.youtube.com/vi/24hQyT76kcY/hqdefault.jpg" width="300" height="150"
/>](https://www.youtube.com/embed/24hQyT76kcY)

### How do I reach out for mina-portal snap support?
- If you find a bug in our MinaPortal, you can open an issue in our github [repository](https://github.com/sotatek-dev/mina-snap), we will try to resolve it.
- MinaPortal community email support: [devrel@minafoundation.com](mailto:devrel@minafoundation.com) 
- MinaPortal Community Discord: https://discord.com/channels/484437221055922177/1145999516558958592

