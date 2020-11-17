[More P2SH Test Data](https://github.com/bitcoinjs/bitcoinjs-lib/blob/master/test/fixtures/p2sh.json)

![image](https://user-images.githubusercontent.com/65119838/99394880-4cbe5d80-28e8-11eb-88b7-b0222f28e0a6.png)
![image](https://user-images.githubusercontent.com/65119838/99394902-58aa1f80-28e8-11eb-80b4-70c13698e88e.png)
![image](https://user-images.githubusercontent.com/65119838/99394921-619af100-28e8-11eb-8ed1-1738f8a00bf9.png)



```
    {
      "description": "p2sh-p2wpkh, in and out (from redeem w/ witness)",
      "arguments": {
        "redeem": {
          "output": "OP_0 c30afa58ae0673b00a45b5c17dff4633780f1400",
          "witness": [
            "3045022100e4fce9ec72b609a2df1dc050c20dcf101d27faefb3e686b7a4cb067becdd5e8e022071287fced53806b08cf39b5ad58bbe614775b3776e98a9f8760af0d4d1d47a9501",
            "03e15819590382a9dd878f01e2f0cbce541564eb415e43b440472d883ecd283058"
          ]
        }
      },
      "expected": {
        "name": "p2sh",
        "address": "325CuTNSYmvurXaBmhNFer5zDkKnDXZggu",
        "hash": "0432515d8fe8de31be8207987fc6d67b29d5e7cc",
        "output": "OP_HASH160 0432515d8fe8de31be8207987fc6d67b29d5e7cc OP_EQUAL",
        "input": "0014c30afa58ae0673b00a45b5c17dff4633780f1400",
        "witness": [
          "3045022100e4fce9ec72b609a2df1dc050c20dcf101d27faefb3e686b7a4cb067becdd5e8e022071287fced53806b08cf39b5ad58bbe614775b3776e98a9f8760af0d4d1d47a9501",
          "03e15819590382a9dd878f01e2f0cbce541564eb415e43b440472d883ecd283058"
        ]
      }
    }
```