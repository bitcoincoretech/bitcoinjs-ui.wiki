[More P2WPKH Test Data](https://github.com/bitcoinjs/bitcoinjs-lib/blob/master/test/fixtures/p2wpkh.json)

![image](https://user-images.githubusercontent.com/65119838/99374711-89c82700-28cb-11eb-8088-cbe5cfedf9c1.png)


```

    {
      "description": "witness/output from pubkey/signature",
      "arguments": {
        "pubkey": "030000000000000000000000000000000000000000000000000000000000000001",
        "signature": "300602010002010001"
      },
      "expected": {
        "name": "p2wpkh",
        "address": "bc1qz69ej270c3q9qvgt822t6pm3zdksk2x35j2jlm",
        "hash": "168b992bcfc44050310b3a94bd0771136d0b28d1",
        "output": "OP_0 168b992bcfc44050310b3a94bd0771136d0b28d1",
        "input": "",
        "witness": [
          "300602010002010001",
          "030000000000000000000000000000000000000000000000000000000000000001"
        ]
      }
    }

```