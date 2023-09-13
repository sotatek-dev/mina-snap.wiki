Here are some frequently asked questions about Mina-snap and its usage:
### What are MetaMask Snaps?
MetaMask Snaps is a system that enables the expansion of MetaMask capabilities through isolated programs called snaps.
### What is Mina-snap?
Mina-snap is a project designed to allow users to interact with the Mina protocol using MetaMask Snaps.
### Is Mina-snap stable for production use?
Currently, MetaMask Snaps is in a pre-release state. Exercise caution and follow provided guidelines.
### How to install the snap?
The zkApp will have a connect button that calls the 'wallet_requestSnaps' method. Once the user clicks the button,  an install prompt appears on Metamask. This is how the method gets triggered.
```javascript
 ethereum.request({ 
   method: 'wallet_requestSnaps', 
   params: { “npm:mina-snap”: { version: `^${version}` } } 
})
```
The user will need to accept all permissions that the snap requires and then the mina-snap will be available.

### How to use the mina-snap’s features?
To use mina-snap’s features, call the 'wallet_invokeSnap' method with the following parameters. Replace the ‘snapMethodName’ with the methods [here](https://www.npmjs.com/package/mina-snap).
```javascript
ethereum.request({ 
   method: 'wallet_invokeSnap', 
   params: { 
      snapId: “npm:mina-snap”, 
      request: { method: `${snapMethodName}`, }, 
   }, 
})
```
### What does the snap do?
You can find all these mina-snap’s features in the ‘Methods’ section of the package [here](https://www.npmjs.com/package/mina-snap). (Take note that you can only send zkApp transactions on the Berkeley testnet at the moment)

Click on the picture below to watch a demo video showing how a user can switch networks and send tokens.

[<img src="https://img.youtube.com/vi/Rs0beJZlRWQ/hqdefault.jpg" width="300" height="150"
/>](https://www.youtube.com/embed/Rs0beJZlRWQ)

### What does the mina-snap not do?
This mina-snap does not store your private keys on any servers. All your keys are derived and managed in the Metamask extension.

### What is the Mina Mainnet?
This is the live Mina blockchain. The mina-snap can connect to this network and send Mina tokens to other accounts. This network does not currently support zkApps.

### What is the Mina Berkeley testnet ?
This is the test Mina blockchain which supports zkApps. 

### What is a zkApp?
[zkApps](https://docs.minaprotocol.com/zkapps) (zero knowledge apps) are Mina Protocol smart contracts powered by zero knowledge proofs, specifically using zk-SNARKs. zkApps generate proofs on the client which are then verified on-chain. This allows for private computation and state that can be either private or public.

### How do I connect the MinaPortal to MetaMask
Go to https://minaportal.sotatek.works/ in your chrome browser and click the "Connect To MetaMask" button. 

Click on the picture below to watch a demo video showing how a user can connect the MinaPortal to MetaMask.

[<img src="https://img.youtube.com/vi/24hQyT76kcY/hqdefault.jpg" width="300" height="150"
/>](https://www.youtube.com/embed/24hQyT76kcY)

### How do I reach out for mina-snap support?
- If you find a bug in our mina-snap, you can open an issue in our github [repository](https://github.com/sotatek-dev/mina-snap), we will try to resolve it.
- Mina-snap community email support: [David.Sedgwick@minafoundation.com](mailto:David.Sedgwick@minafoundation.com) [Philip.Halsall@minafoundation.com](mailto:Philip.Halsall@minafoundation.com) 
- Mina-snap Community Discord: https://discord.com/channels/484437221055922177/1145999516558958592