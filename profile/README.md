<div align="center">
<img src="img/zelora-woven.webp" width="100%" alt="A loom weaves the Zelora logo and the words: Private ZEC for token holders">

**Tokens on BNB Chain pay their holders in shielded ZEC.**<br>
Nobody can tell which holder a claim belongs to.

[Website](https://zelora.zerobots.network) &nbsp;&nbsp; [Documentation](https://zelora.zerobots.network/#/docs) &nbsp;&nbsp; [X @ZeloraHQ](https://x.com/ZeloraHQ) &nbsp;&nbsp; [Telegram news](https://t.me/zelora_network) &nbsp;&nbsp; [Chat](https://t.me/zelora_chat)
</div>

## One reward, four hands

<img src="img/zelora-way.webp" width="100%" alt="A project fills a pot for its holders. A holder claims with a proof that names nobody. A payer sends the ZEC in a shielded payment. The contract checks the payment, then pays the payer.">

The contract on BNB Chain checks the shielded Zcash payment itself: the block work, the place of the transaction in the block, and the encrypted note. It pays the payer only after that check.

## Two sides of the cloth

| The front, open to everyone | The back, hidden |
| :-- | :-- |
| Which wallets are on the list, and which joined | Which holder a claim belongs to |
| How big one reward is | Who owns the Zcash address that was paid |
| When a claim was made and when it was paid | Where the holder sends the ZEC afterwards |

A claim hides among all entries of its pot, so a large pot hides more than a small one.

## Threads you can pull

These ran on BNB testnet and Zcash testnet on 26 December 2026.

| What happened | See it |
| :-- | :-- |
| Four rewards paid in one shielded transaction, 178 seconds after the payer took them | [settlement on BscScan](https://testnet.bscscan.com/tx/0x7f9416cd378342347dcbe31cfae9af17ac584f836fdcfb56f2d9bdd32cb850ce) |
| Our test visitor joined with one signature, claimed, and was paid together with two others | [settlement on BscScan](https://testnet.bscscan.com/tx/0xb59558f0b672289597aa11cdee444ea659859f19e04e0a546082a94d3c8afc31) |
| Encrypted dollars sealed, sent and opened in 64 seconds, with Zama | [transfer with a hidden amount](https://testnet.bscscan.com/tx/0xc24ca45688d1a8fd6dee8b402db1c285259af24419af2bfd4773e851694d5f60) |

## The contracts, on BNB testnet

| Contract | Address |
| :-- | :-- |
| Pots | [`0x39e7c7dfd697263a41886a9a1adc7253755c8f91`](https://testnet.bscscan.com/address/0x39e7c7dfd697263a41886a9a1adc7253755c8f91) |
| Zcash payment check | [`0xf44fcc7bcf2087731d95378f1cd5090eda0e7f1b`](https://testnet.bscscan.com/address/0xf44fcc7bcf2087731d95378f1cd5090eda0e7f1b) |
| Funds that open pots by themselves | [`0x02803c7a20f89ab60c19476782df44e0503d905a`](https://testnet.bscscan.com/address/0x02803c7a20f89ab60c19476782df44e0503d905a) |
| Sealed dollar | [`0x29cc5fc373b63ed5490ca870dbbba37286774b63`](https://testnet.bscscan.com/address/0x29cc5fc373b63ed5490ca870dbbba37286774b63) |

Zelora runs on test networks. The coins have no value, and the code is not audited.
