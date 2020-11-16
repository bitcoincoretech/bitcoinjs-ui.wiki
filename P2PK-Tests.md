[More P2PK Test Data](https://github.com/bitcoinjs/bitcoinjs-lib/blob/master/test/fixtures/p2pk.json)

![image](https://user-images.githubusercontent.com/65119838/99273302-808a7c00-2831-11eb-8ce4-4d2473e90f54.png)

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