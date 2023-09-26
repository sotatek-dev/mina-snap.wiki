# MinaPortal Wiki

Welcome to the `MinaPortal` Wiki page! This page is designed to provide all essential information, answers to common questions, and resources for users and developers interested in utilizing the `mina-portal snap` to interact with MetaMask. 

##### Table of Contents
- [About MinaPortal](#about-MinaPortal)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Sending zkApp Transactions](#sending-zkApp-transactions)
- [Running MinaPortal on a local machine](#running-minaportal-on-a-local-machine)
- [Contact](#contact)

## About MinaPortal
The MinaPortal is an open beta wallet, built to use the `mina-portal snap`. The `mina-portal snap` allows MetaMask users to interact with the [Mina protocol](https://docs.minaprotocol.com/) using [MetaMask Snaps](https://metamask.io/snaps/) - a powerful system that expands the capabilities of your MetaMask wallet via isolated, secure and customizable programs known as "snaps".  MinaPortal focuses on facilitating interactions with the Mina protocol, providing users with the abilility to send and receive `mina` payments, manage `Mina` accounts, and send transactions to [zkApps](https://docs.minaprotocol.com/zkapps). The `MinaPortal` also demonstrates how to use the `mina-portal snap` in your [zkApp](https://docs.minaprotocol.com/zkapps). 

 

## Architecture
To use the `MinaPortal` ensure you have MetaMask installed in your browser and then visit https://minaportal.sotatek.works/. The MetaMask `mina-portal snap` is provided by [npm](https://www.npmjs.com/package/mina-portal). The following diagram describes the workflow for using the `MinaPortal` and the `mina-portal snap`. 

![mina-portal-snap-diagram](https://github.com/sotatek-dev/mina-snap/assets/91039977/66e44642-de0d-4c31-9a1a-066148525b79)



Click on the picture below to watch a video showing how to connect the `MinaPortal` to MetaMask.

[<img src="https://img.youtube.com/vi/24hQyT76kcY/hqdefault.jpg" width="300" height="150"
/>](https://www.youtube.com/embed/24hQyT76kcY)


Once the `MinaPortal` is connected to MetaMask, a new Mina account is automatically generated. The following account details can be obtained using the [MetaMask Snap API](https://www.npmjs.com/package/mina-portal):
- Account Address
- Account Balance

The `MinaPortal` uses the `mina-portal snap` to interact with MetaMask to sign transactions and submit them to the network.

## Getting Started

The `MinaPortal` shows how you interact with [Mina protocol](https://docs.minaprotocol.com/) with these steps:

### Install MetaMask
Before you begin, make sure you have MetaMask installed in your browser. If you haven't already installed it, you can download it from [metamask.io](https://metamask.io/).

### Request the Snap
Your zkApp (Zero-Knowledge Application) will need to request the `mina-portal snap` from [npm](https://www.npmjs.com/package/mina-portal) with the Ethereum Provider. This process fetches the `mina-portal snap`:

To request the `mina-portal snap`, use the following Ethereum JSON-RPC request:

```javascript
ethereum.request({
  method: 'wallet_requestSnaps',
  params: { "npm:mina-portal": { version: `^${snapVersion}` } }
});

### Invoke Snap's methods
Once installed we can invoke the snap methods by calling:
```javascript
ethereum.request({ 
   method: 'wallet_invokeSnap', 
   params: { 
      snapId: “npm:mina-portal”, 
      request: { method: `${methodName}`, }, 
   }, 
});
```
You will able to find all `mina-portal snap` methods [here](https://www.npmjs.com/package/mina-portal)

## Sending zkApp Transactions
The `MinaPortal` supports zkApp transactions by using the "mina_sendTransaction" method. Sending transactions requires the compiled zkApp and source code.

****Note****: As of 2023 August, this method is only available on the Berkeley network. This will be supported on the Mainnet after the Berkeley Hard Fork.

- To make zkApp transactions with your smart contract, you will need to have the built file of the smart contract. You can learn more about how to write a zkApp smart contract [here](https://docs.minaprotocol.com/zkapps).
- Install [o1js](https://www.npmjs.com/package/o1js) on your zkApp and use it to make the transaction.
- Then submit your transaction by calling the “mina_sendTransaction" method.

### Send Transaction Example
```javascript
import { Mina, PublicKey, fetchAccount, Field } from 'o1js';

(async() => {
    const { <Your smart contract class name> } = await import(<Path to your built smart contract>);
    const zkAppAddress = <Your deployed smart contract address>
    const graphqlEndpoint = <replace the graphql endpoint here>
    const zkApp = new <Your smart contract class name>(PublicKey.fromBase58(zkAppAddress));
    Mina.setActiveInstance(Mina.Network(<graphqlEndpoint>));
    <Your smart contract class name>.compile();
    const account = await fetchAccount({publicKey: zkAppAddress, ...zkApp}, <graphqlEndpoint>);
    const tx = await Mina.transaction({
        sender: PublicKey.fromBase58(<sender address>),
        fee: <replace the fee here>
    }, () => {
        zkApp.update(<your parameter>);
    });
    const provedTx = await tx.prove();
    await ethereum.request({
      method: 'wallet_invokeSnap',
      params: {
        snapId: <the mina-portal snap id>,
        request: {
          method: 'mina_sendTransaction',
          params: {
            transaction: tx.toJSON(),
            feePayer: {
              fee: <replace the fee here>,
              memo: <user' memo>,
            }
          }
        },
      },
    });
})();
```

Click on the picture below to watch a demo video on how a user can send a transaction.

[<img src="https://img.youtube.com/vi/emRnRA7jgW4/hqdefault.jpg" width="300" height="150"
/>](https://www.youtube.com/embed/emRnRA7jgW4)

## Running MinaPortal on a local machine
To run the MinaPortal on your local machine:
- Clone the [MinaPortal repository](https://github.com/sotatek-dev/mina-snap)  and run the `mina-portal snap` using the following commands:
```
git clone https://github.com/sotatek-dev/mina-snap.git  
yarn install 
yarn start
```
This will set up the `mina-portal snap`, allowing you to explore its capabilities.

### Important Notes
- Transpilation of TypeScript to JavaScript is handled using Babel. When using the CLI to build, ensure that the transpilationMode is set to localOnly  (default) or localAndDeps.
- For the global wallet type to function as expected, ensure you add the following configuration to your tsconfig.json  file:
```javascript
"files": ["./node_modules/@metamask/snap-types/global.d.ts"]
```

## Contact
For questions, assistance, or discussions related to Mina Portal, you can reach out through the following channels:
- Email:  David.Sedgwick@minafoundation.com
- GitHub Repository: https://github.com/sotatek-dev/mina-snap
