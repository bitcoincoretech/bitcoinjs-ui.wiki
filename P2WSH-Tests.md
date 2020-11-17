[More P2WSH Test Data](https://github.com/bitcoinjs/bitcoinjs-lib/blob/master/test/fixtures/p2wsh.json)

![image](https://user-images.githubusercontent.com/65119838/99393906-b473a900-28e6-11eb-91b8-f4644943f9fa.png)
![image](https://user-images.githubusercontent.com/65119838/99393968-cbb29680-28e6-11eb-9f2f-12150b5ea8b4.png)
![image](https://user-images.githubusercontent.com/65119838/99394029-e71da180-28e6-11eb-901c-263f65561414.png)

```
    {
      "description": "p2wsh-p2pkh, in and out (from redeem, transformed to witness)",
      "arguments": {
        "redeem": {
          "output": "OP_DUP OP_HASH160 c30afa58ae0673b00a45b5c17dff4633780f1400 OP_EQUALVERIFY OP_CHECKSIG",
          "input": "3045022100e4fce9ec72b609a2df1dc050c20dcf101d27faefb3e686b7a4cb067becdd5e8e022071287fced53806b08cf39b5ad58bbe614775b3776e98a9f8760af0d4d1d47a9501 03e15819590382a9dd878f01e2f0cbce541564eb415e43b440472d883ecd283058"
        }
      },
      "expected": {
        "name": "p2wsh",
        "address": "bc1qusxlgq9quu27ucxs7a2fg8nv0pycdzvxsjk9npyupupxw3y892ss2cq5ar",
        "hash": "e40df400a0e715ee60d0f754941e6c784986898684ac59849c0f026744872aa1",
        "output": "OP_0 e40df400a0e715ee60d0f754941e6c784986898684ac59849c0f026744872aa1",
        "redeem": {
          "input": ""
        },
        "input": "",
        "witness": [
          "3045022100e4fce9ec72b609a2df1dc050c20dcf101d27faefb3e686b7a4cb067becdd5e8e022071287fced53806b08cf39b5ad58bbe614775b3776e98a9f8760af0d4d1d47a9501",
          "03e15819590382a9dd878f01e2f0cbce541564eb415e43b440472d883ecd283058",
          "76a914c30afa58ae0673b00a45b5c17dff4633780f140088ac"
        ]
      }
    }

```