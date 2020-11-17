[More P2WPKH Test Data](https://github.com/bitcoinjs/bitcoinjs-lib/blob/master/test/fixtures/p2wpkh.json)

![image](https://user-images.githubusercontent.com/65119838/99397110-467db080-28eb-11eb-9033-0aa2c147754d.png)
![image](https://user-images.githubusercontent.com/65119838/99397158-5ac1ad80-28eb-11eb-82de-bfb8cb393a90.png)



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