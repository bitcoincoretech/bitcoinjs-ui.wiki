[More Transaction Test Data](https://github.com/bitcoinjs/bitcoinjs-lib/blob/master/test/fixtures/transaction.json)

![image](https://user-images.githubusercontent.com/65119838/99422821-9b7bef80-2908-11eb-8681-772490c8ee87.png)
![image](https://user-images.githubusercontent.com/65119838/99422948-b8b0be00-2908-11eb-8ea2-ebf07c681829.png)
![image](https://user-images.githubusercontent.com/65119838/99423024-ccf4bb00-2908-11eb-8000-19964f16b88d.png)


```
{
      "description": "P2SH P2WSH P2PK",
      "id": "da24fd5a422f72e3bde593628c2b47ff9ca7454e1f3ba5fb916344c218d31052",
      "hash": "5210d318c2446391fba53b1f4e45a79cff472b8c6293e5bde3722f425afd24da",
      "hex": "0100000001e0779d448aaa203a96b3de14d0482e26dd75a4278ae5bb6d7cc18e6874f3866000000000232200200f9ea7bae7166c980169059e39443ed13324495b0d6678ce716262e879591210ffffffff0160ea0000000000001976a914851a33a5ef0d4279bd5854949174e2c65b1d450088ac00000000",
      "whex": "01000000000101e0779d448aaa203a96b3de14d0482e26dd75a4278ae5bb6d7cc18e6874f3866000000000232200200f9ea7bae7166c980169059e39443ed13324495b0d6678ce716262e879591210ffffffff0160ea0000000000001976a914851a33a5ef0d4279bd5854949174e2c65b1d450088ac024730440220014207a5f0601ed7b3c3f9d82309b32e8f76dd6776a55cb5f8684b9ff029e0850220693afd7b69471b51d9354cc1a956b68b8d48e32f6b0ad7a19bb5dd3e4499179a012321038de63cf582d058a399a176825c045672d5ff8ea25b64d28d4375dcdb14c02b2bac00000000",
      "raw": {
        "version": 1,
        "ins": [
          {
            "hash": "e0779d448aaa203a96b3de14d0482e26dd75a4278ae5bb6d7cc18e6874f38660",
            "index": 0,
            "script": "00200f9ea7bae7166c980169059e39443ed13324495b0d6678ce716262e879591210",
            "witness": [
              "30440220014207a5f0601ed7b3c3f9d82309b32e8f76dd6776a55cb5f8684b9ff029e0850220693afd7b69471b51d9354cc1a956b68b8d48e32f6b0ad7a19bb5dd3e4499179a01",
              "21038de63cf582d058a399a176825c045672d5ff8ea25b64d28d4375dcdb14c02b2bac"
            ]
          }
        ],
        "outs": [
          {
            "value": 60000,
            "script": "OP_DUP OP_HASH160 851a33a5ef0d4279bd5854949174e2c65b1d4500 OP_EQUALVERIFY OP_CHECKSIG"
          }
        ],
        "locktime": 0
      },
      "coinbase": false,
      "virtualSize": 148,
      "weight": 591
    }
```