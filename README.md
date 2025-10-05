# Transact with Bitcoin Core and your COLDCARD

In this exercise, you'll transact with just Bitcoin Core and your COLDCARD.

We won't be using any other software - just your node and a COLDCARD.

Before we get going...

- **This is an educational exercise for fun and to prove you could transact with the bare essentials.**  
- **You should continue using your existing setup and NOT perform this exercise with any existing wallet holding any meaningful amount of bitcoin.**

## Assumptions
- You run your node on a regular computer with access to the command line and bitcoin-cli.  
- You are comfortable using `bitcoin-cli` to issue basic commands.  
- You know what a PSBT is.  
- You know what `signet` is and will be using it for this exercise; the instructions in this exercise assume signet.  
- You have some signet coins.  
- You have a **spare COLDCARD** to play around with that **is NOT set up with an existing wallet you need access to**.

## Setup
- Start up your node in signet mode: `bitcoind -signet -daemon`  
- Wait for the node to fully sync the signet chain.  
- Initialize your COLDCARD (Mk4 or Q) with a new seed.  
- Put your COLDCARD in testnet4 mode: `Advanced/Tools -> Danger Zone -> Testnet Mode -> Testnet4`  
- https://mempool.space/signet/ can be used to monitor and explore your test transactions.

## Step 1 - Create the Wallet in Bitcoin Core

Export the wallet setup from your COLDCARD to an SD card via:  
- `Advanced/Tools -> Export Wallet -> Bitcoin Core`

The COLDCARD creates `bitcoin-core.txt`; copy it to your node.

Next, use bitcoin-cli to create a new wallet:
```
bitcoin-cli -signet createwallet mycoldcard true
```
In the example above, we are creating a new wallet named 'mycoldcard'.  

The `true` value we pass is important - it tells Bitcoin Core to create a 'watch-only' wallet and that the external COLDCARD will handle all the signing.

## Step 2 - Import the Wallet Descriptors
The `bitcoin-core.txt` file is actually a Markdown file and contains links to Coinkite's own instructions!

If you look at the file in plain text, you should be able to identify a section for the native SegWit descriptors.

The SegWit descriptor import command is listed under the **`p2wpkh`** section:
> p2wpkh: [native segwit]  
>  
> importdescriptors  
> '[{"active": true, "timestamp": "now", "range": [0, 100], "internal": false, "desc": "wpkh([7cd443f2/84h/1h/0h]...]'  
>
> p2tr: [taproot]  
>  
> importdescriptors '[{"active": true, "timestamp": "now", "range": [0, 100], "internal": false, "desc": "tr([7cd443f2/86h/1h/0h]..]'

Next, run the `importdescriptors` command (note I added the signet flag and our wallet name to the command).

```bash
bitcoin-cli -signet -rpcwallet=mycoldcard importdescriptors '[{"active": . . . "#g84cnv99"}]'
```

It's important to note that if the wallet already has funds and transactions, you will need to trigger a rescan of the chain so the node knows about them. You can do this after the `importdescriptors` command finishes. In this example, we are rescanning from block 220,000:
```
bitcoin-cli -signet -rpcwallet=mycoldcard rescanblockchain 220000
```

Now your wallet is set up in Bitcoin Core. Let's move some funds!

## Step 3 - Receive Some Funds

Before we send any funds using your new minimalist setup, we need some bitcoin in our wallet.

We need a new receive address. We can get one via the following command:

```bash
bitcoin-cli -signet -rpcwallet=mycoldcard getnewaddress
```

Send some signet funds to that address. You can check when they are received/confirmed via mempool.space or via:

```bash
bitcoin-cli -signet -rpcwallet=mycoldcard getwalletinfo
```

## Step 4 - Send Some Funds

Once we have some funds in our wallet, we can practice sending some.

First, we create a PSBT for the COLDCARD to sign using the `walletcreatefundedpsbt` command:

```bash
bitcoin-cli -signet -rpcwallet=mycoldcard -named walletcreatefundedpsbt \
inputs='[]' \
outputs='{"tb1qhzq2wp5e09pdhdd6h36eegf0g2myu72624lr9n":"0.0000125"}' \
fee_rate=3
```
In the command above, we are:
- Telling our node to select which UTXOs to use by providing a blank set of inputs.  
- Telling our node which address to send the funds to, e.g. `tb1qhzq2wp5e09pdhdd6h36eegf0g2myu72624lr9n`.  
- Telling our node the amount we want to send **in bitcoin, NOT sats** - in this example, we are sending 1,250 sats.  
- Telling our node the fee rate we want to use **in sats per vB** - in this example, miners get 3 sats per vB.

The command will output something similar to:
```bash
{
  "psbt": "cHNidP...gAAAAA=",
  "fee": 0.00000627,
  "changepos": 1
}
```
Copy all the PSBT data between the quotes [`cHNidP...gAAAAA=`] and save it to a file (for example, `my-payment.psbt`) on an SD card.  
- Sign the PSBT on the SD card using the COLDCARD.  
- Copy the signed transaction file from the SD card to the node.

Next, we want to turn the PSBT data into raw hex so we can send it to the network.  
- Copy all the data from the signed transaction file [cHNi...AYAAAAA].

Convert it to hex using the `finalizepsbt` command:

```bash
bitcoin-cli -signet -rpcwallet=mycoldcard finalizepsbt cHNi...AYAAAAA
```

Finally, grab all the data between the quotes from the hex value returned from the `finalizepsbt` command: 

```bash
{
  "hex": "02...00",
  "complete": true
}
```

Send the hex data to the signet network:

```bash
bitcoin-cli -signet -rpcwallet=mycoldcard sendrawtransaction 02...00
```
The command will return a transaction ID indicating the transaction was accepted and is currently being transmitted among signet nodes!

In the example above, I used an address from the wallet itself, basically just sending funds to myself.

This means I can check that I received the expected amount in a new UTXO in my wallet:

```bash
bitcoin-cli -signet -rpcwallet=mycoldcard listunspent
```

We can see a 1,250 satoshi UTXO in our unspent funds as expected:

```bash
{
    "txid": "aedeca3e501c8163a0e80cb83c5e6da9009fad42fd9365e9fed1d55a0d9feda7",
    "vout": 0,
    "address": "tb1qhzq2wp5e09pdhdd6h36eegf0g2myu72624lr9n",
    ...
    "amount": 0.00001250,
    ...
}
```

## Step 5 - Sweep the Whole Wallet

Once you're done sending individual transactions, you can sweep all the UTXOs to a single address.

You can follow the same workflow as before, but instead of using the `walletcreatefundedpsbt` command, use the `sendall` command:

```bash
bitcoin-cli -signet -named -rpcwallet=mycoldcard sendall \
  recipients='["tb1qzhequ5d2cdenah4t5e4as90fhygeuflej80egh"]' \
  options='{ 
    "add_to_wallet": false,
    "fee_rate": 4
  }'
```

## Final Thoughts
The COLDCARD device is such an amazing tool, allowing us to interact directly and securely with the network. The fact that Coinkite never created their own wallet software and took a protocol-first approach results in frictionless interaction with Bitcoin Core. Once again, be careful when playing around with new techniques so you don't lose any bitcoin - if in doubt, don't do it! I hope you enjoyed this exercise and gained more confidence in your ability to use a minimal setup and be less reliant on specific wallet software.
