[More P2PK Test Data](https://github.com/bitcoinjs/bitcoinjs-lib/blob/master/test/fixtures/p2pk.json)

![image](https://user-images.githubusercontent.com/65119838/99394267-467bb180-28e7-11eb-9ba1-77fdbdb2d358.png)


```
    {
      "description": "input/output from output/signature",
      "arguments": {
        "output": "030000000000000000000000000000000000000000000000000000000000000001 OP_CHECKSIG",
        "signature": "300602010002010001"
      },
      "expected": {
        "name": "p2pk",
        "pubkey": "030000000000000000000000000000000000000000000000000000000000000001",
        "input": "300602010002010001",
        "witness": []
      }
    }
```