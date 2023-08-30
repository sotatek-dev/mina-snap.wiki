# mina-snap Wiki/FAQ

Welcome to the mina-snap Wiki/FAQ page! This page is designed to provide all essential information, answers to common questions, and resources for users and developers interested in utilizing the mina-snap project to interact with MetaMask.

## Table of Contents
- [About mina-snap](#about-mina-snap)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [FAQ](#faq)
- [Contact](#contact)

## About mina-snap
Mina-snap enables users to interact with the Mina protocol using MetaMask Snaps - a powerful system that expands the capabilities of your MetaMask wallet via isolated, customizable programs known as "snaps". Mina-snap specifically focuses on facilitating interactions with the Mina protocol, providing users with a seamless experience.

## Architecture
The Metamask mina-snap is provided by the [mina-snap - npm](https://www.npmjs.com/package/mina-snap). The following diagram describes the workflow for using the mina-snap, more detail is provided in [Getting Started](https://docs.google.com/document/d/1BEWuLNLswe2wCC2d2MeVhOj4PEaPQ5thTkFw7GocNDY/edit#heading=h.cg7t7h9pdc0k).
![diagramgram](https://github.com/sotatek-dev/mina-snap/assets/91039977/8b001538-df8c-460e-86a5-300a623fe60c)
Once the snap is installed, a new Mina account is automatically generated. The following account details can be obtained using the  [Metamask Snap API](https://www.npmjs.com/package/mina-snap):
- Account Address
- Account Balance 
The snap can also be used to sign transactions and submit them to the network.

## Getting Started

Use the mina-snap to interact with the Mina protocol with these steps:

## Install MetaMask
Before you begin, make sure you have MetaMask installed in your browser. If you haven't already installed it, you can download it from [metamask.io](https://metamask.io/).

## Request the Snap
Your zkApp (Zero-Knowledge Application) will need to request the mina-snap with the Ethereum Provider. This process fetches the mina-snap:

To request the mina-snap, use the following Ethereum JSON-RPC request:

```javascript
ethereum.request({
  method: 'wallet_requestSnaps',
  params: { "npm:mina-snap": { version: `^${snapVersion}` } }
});

## Invoke Snap's methods
Once installed we can invoke the snap methods by calling:
```javascript
ethereum.request({ 
   method: 'wallet_invokeSnap', 
   params: { 
      snapId: “npm:mina-snap”, 
      request: { method: `${methodName}`, }, 
   }, 
});
```
You will able to find all mina-snap methods [here](https://www.npmjs.com/package/mina-snap)

## Sending zkApp Transactions
The mina-snap supports zkApp transactions by using the "mina_sendTransaction" method. Sending transactions requires the compiled zkApp and source code.

****Note****: As of 2023 August , this method is only available on the Berkeley network. This will be supported on the Mainnet after the Berkeley Hard Fork.

- To make zkApp transactions with your smart contract, you will need to have the built file of the smart contract. You can learn more about how to write a zkApp smart contract [here](https://docs.minaprotocol.com/zkapps).
- Install [snarkyjs](https://www.npmjs.com/package/snarkyjs) on your zkApp and use it to make the transaction.
- Then submit your transaction by calling the “mina_sendTransaction" method.

### Send Transaction Example
```javascript
import { Mina, isReady, PublicKey, fetchAccount, Field } from 'snarkyjs';

(async() => {
    await isReady;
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
        snapId: <the mina snap id>,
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

## Running mina-snap on a local machine
To run the mina-snap on your local machine:
- Clone the [Mina-snap repository](https://github.com/sotatek-dev/mina-snap)  and run the snap using the following commands:
```
git clone https://github.com/sotatek-dev/mina-snap.git  
yarn install 
yarn start
```
This will set up the snap, allowing you to explore its capabilities.

### Important Notes
- Transpilation of TypeScript to JavaScript is handled using Babel. When using the CLI to build, ensure that the transpilationMode  is set to localOnly  (default) or localAndDeps.
- For the global wallet type to function as expected, ensure you add the following configuration to your tsconfig.json  file:
```javascript
"files": ["./node_modules/@metamask/snap-types/global.d.ts"]
```