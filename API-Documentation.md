### Configurations

<!--- mina_networkConfig -->
<details>
  <summary>
    <b>mina_networkConfig</b>
  </summary>
  <p></p>

```ts
const result = await ethereum.request({
  method: "wallet_invokeSnap",
  params: {
    snapId: "npm:mina-portal",
    request: {
      method: "mina_networkConfig",
    },
  },
});
```

Returns the current network configurations

```ts
type ResponseNetworkConfig = {
  name: string;
  gqlUrl: string;
  gqlTxUrl: string;
  explorerUrl: string;
  token: {
    name: string;
    coinType: number;
    symbol: string;
    decimals: number;
  };
};
```

</details>

---

<!--- mina_changeNetwork -->
<details>
  <summary>
    <b>mina_changeNetwork</b>
  </summary>
  <p></p>

```ts
const result = await ethereum.request({
  method: "wallet_invokeSnap",
  params: {
    snapId: "npm:mina-portal",
    request: {
      method: "mina_changeNetwork",
      params: {
        networkName: NetworkName,
      },
    },
  },
});
```

The accepted values of the `NetworkName` are:

```ts
enum ENetworkName {
  MAINNET = "Mainnet",
  DEVNET = "Devnet",
  BERKELEY = "Berkeley",
}
```

Changes to the selected network and returns the selected network configurations.

```ts
type NetworkConfig = {
  name: string;
  gqlUrl: string;
  gqlTxUrl: string;
  explorerUrl: string;
  token: {
    name: string;
    coinType: number;
    symbol: string;
    decimals: number;
  };
};
```

</details>

---

### Account

<!--- mina_createAccount -->
<details>
  <summary>
    <b>mina_createAccount</b>
  </summary>
  <p></p>

```ts
const accountName: string = "Account1";
const result = await ethereum.request({
  method: "wallet_invokeSnap",
  params: {
    snapId: "npm:mina-portal",
    request: {
      method: "mina_createAccount",
      params: {
        name: accountName,
      },
    },
  },
});
```

Creates and returns a new account

```ts
type CreateAccountResult = {
  name: string;
  address: string;
  balance: string;
  inferredNonce: string;
};
```

</details>

---

<!--- mina_accountList -->
<details>
  <summary>
    <b>mina_accountList</b>
  </summary>
  <p></p>

```ts
const result = await ethereum.request({
  method: "wallet_invokeSnap",
  params: {
    snapId: "npm:mina-portal",
    request: {
      method: "mina_accountList",
    },
  },
});
```

Returns the accounts of the user.

```ts
type AccountListResult = {
  name: string;
  address: string;
  index?: number;
  balance?: { total: string };
  isImported?: boolean;
}[];
```

</details>

---

<!--- mina_changeAccount -->
<details>
  <summary>
    <b>mina_changeAccount</b>
  </summary>
  <p></p>

```ts
const result = await ethereum.request({
  method: "wallet_invokeSnap",
  params: {
    snapId: "npm:mina-portal",
    request: {
      method: "mina_changeAccount",
      params: {
        accountIndex,
        isImported,
      },
    },
  },
});
```

Change the current account to the selected account.

</details>

---

<!--- mina_accountInfo -->
<details>
  <summary>
    <b>mina_accountInfo</b>
  </summary>
  <p></p>

```ts
const result = await ethereum.request({
  method: "wallet_invokeSnap",
  params: {
    snapId: "npm:mina-portal",
    request: {
      method: "mina_accountInfo",
    },
  },
});
```

Get current account information

To get the token account, you need to pass a `tokenId: string` as a parameter:
```ts
const result = await ethereum.request({
  method: "wallet_invokeSnap",
  params: {
    snapId: "npm:mina-portal",
    request: {
      method: "mina_accountInfo",
      params: { tokenId }
    },
  },
});
```

```ts
type Account = {
  name: string;
  publicKey: string;
  balance: { total: string };
  inferredNonce: string;
  nonce: string;
};
```

</details>

---

<!--- mina_importAccountByPrivateKey -->
<details>
  <summary>
    <b>mina_importAccountByPrivateKey</b>
  </summary>
  <p></p>

```ts
const result = await ethereum.request({
  method: "wallet_invokeSnap",
  params: {
    snapId: "npm:mina-portal",
    request: {
      method: "mina_importAccountByPrivateKey",
      params: {
        name,
        privateKey,
      },
    },
  },
});
```

Import an account with its private key

```ts
type ImportAccountResult = {
  name: string;
  address: string;
  balance: string;
  inferredNonce: string;
};
```

</details>

---

<!--- mina_exportPrivateKey -->
<details>
  <summary>
    <b>mina_exportPrivateKey</b>
  </summary>
  <p></p>

```ts
const result = await ethereum.request({
  method: "wallet_invokeSnap",
  params: {
    snapId: "npm:mina-portal",
    request: {
      method: "mina_exportPrivateKey",
      params: {
        index, //number
        isImport, //optional boolean
      },
    },
  },
});
```

Return private key of the current account

```ts
type ExportPrivateKeyResult = {
  privateKey: string;
};
```

</details>

---

<!--- mina_editAccountName -->
<details>
  <summary>
    <b>mina_editAccountName</b>
  </summary>
  <p></p>

```ts
const result = await ethereum.request({
  method: "wallet_invokeSnap",
  params: {
    snapId: "npm:mina-portal",
    request: {
      method: "mina_editAccountName",
      params: {
        name, //string
        index, //number
        isImport, //optional boolean
      },
    },
  },
});
```

Edit the name of an account

</details>

---

### Transaction

---

<!--- mina_signMessage -->
<details>
  <summary>
    <b>mina_signMessage</b>
  </summary>
  <p></p>

```ts
const result = await ethereum.request({
  method: "wallet_invokeSnap",
  params: {
    snapId: "npm:mina-portal",
    request: {
      method: "mina_signMessage",
      params: {
        message,
      },
    },
  },
});
```

Sign custom message

```ts
type SignatureResult = {
  data: any;
  publickey: string;
  signature: {
    field: string;
    scalar: string;
  };
};
```

</details>

---

<!--- mina_verifyMessage -->
<details>
  <summary>
    <b>mina_verifyMessage</b>
  </summary>
  <p></p>

```ts
const result = await ethereum.request({
  method: "wallet_invokeSnap",
  params: {
    snapId: "npm:mina-portal",
    request: {
      method: "mina_verifyMessage",
      params: signedData, //type SignatureResult
    },
  },
});
```

Verify signed message. Return a boolean

</details>

---

<!--- mina_sendPayment -->
<details>
  <summary>
    <b>mina_sendPayment</b>
  </summary>
  <p></p>

```ts
const result = await ethereum.request({
  method: "wallet_invokeSnap",
  params: {
    snapId: "npm:mina-portal",
    request: {
      method: "mina_sendPayment",
      params: {
        to,
        amount,
        fee,
        memo,
        nonce,
        validUntil,
      },
    },
  },
});
```

Transfer token on Mina Protocol

```ts
type SendTransactionResult = {
  id: string;
  hash: string;
  isDelegation: boolean;
  kind: string;
};
```

</details>

---

<!--- mina_getTxDetail -->
<details>
  <summary>
    <b>mina_getTxDetail</b>
  </summary>
  <p></p>

```ts
const result = await ethereum.request({
  method: "wallet_invokeSnap",
  params: {
    snapId: "npm:mina-portal",
    request: {
      method: "mina_getTxDetail",
      params: {
        hash,
      },
    },
  },
});
```

Return transaction detail by transaction hash

```ts
type SendTransactionResult = {
  id: string;
  hash: string;
  isDelegation: boolean;
  kind: string;
};
```

</details>

---

<!--- mina_getTxHistory -->
<details>
  <summary>
    <b>mina_getTxHistory</b>
  </summary>
  <p></p>

```ts
const result = await ethereum.request({
  method: "wallet_invokeSnap",
  params: {
    snapId: "npm:mina-portal",
    request: {
      method: "mina_getTxHistory",
      params: {
        limit, //number
        sortBy, // "DATETIME_DESC", "DATETIME_ASC"
        canonical, //boolean
      },
    },
  },
});
```

Return transaction history of the current address

```ts
type TransactionListResult = {
  amount: number;
  dateTime: string;
  failureReason: string;
  fee: number;
  feeToken: string;
  hash: string;
  id: string;
  isDelegation: boolean;
  kind: string;
  memo: string;
  nonce: number;
  receiver: {
    publicKey: string;
  };
  source: {
    publicKey: string;
  };
  status: string;
}[];
```

</details>

---

<!--- mina_sendTransaction -->
<details>
  <summary>
    <b>mina_sendTransaction</b>
  </summary>
  <p></p>

```ts
const result = await ethereum.request({
  method: "wallet_invokeSnap",
  params: {
    snapId: "npm:mina-portal",
    request: {
      method: "mina_sendTransaction",
      params: {
        transaction, // JSON
        feePayer: {
          fee, //string
          memo, //string
        },
      },
    },
  },
});
```

Send ZkApp transaction

</details>

---

### Send ZK Transaction Example

```javascript
import { Mina, isReady, PublicKey, fetchAccount, Field } from 'o1js';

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
