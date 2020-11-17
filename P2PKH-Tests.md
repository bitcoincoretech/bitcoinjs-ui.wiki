[More P2PKH Test Data](https://github.com/bitcoinjs/bitcoinjs-lib/blob/master/test/fixtures/p2pkh.json)

![image](https://user-images.githubusercontent.com/65119838/99394701-f9e4a600-28e7-11eb-85d6-6d66c9a73c41.png)
![image](https://user-images.githubusercontent.com/65119838/99394761-11239380-28e8-11eb-9d51-cd24b2f4e035.png)


```

    {
      "description": "input/output from pubkey/signature",
      "arguments": {
        "pubkey": "030000000000000000000000000000000000000000000000000000000000000001",
        "signature": "300602010002010001"
      },
      "expected": {
        "name": "p2pkh",
        "address": "134D6gYy8DsR5m4416BnmgASuMBqKvogQh",
        "hash": "168b992bcfc44050310b3a94bd0771136d0b28d1",
        "output": "OP_DUP OP_HASH160 168b992bcfc44050310b3a94bd0771136d0b28d1 OP_EQUALVERIFY OP_CHECKSIG",
        "input": "300602010002010001 030000000000000000000000000000000000000000000000000000000000000001",
        "witness": []
      }
    }

```