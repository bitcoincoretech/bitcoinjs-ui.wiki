[More Embed Payment Test Data](https://github.com/bitcoinjs/bitcoinjs-lib/blob/master/test/fixtures/embed.json)

### Test 1 (provide output script)
![image](https://user-images.githubusercontent.com/65119838/99394421-85116c00-28e7-11eb-9d0d-7d7d3f1356e5.png)

```
    {
      "description": "output from output",
      "arguments": {
        "output": "OP_RETURN a3b147dbe4a85579fc4b5a1811e76620560e07267e62b9a0d6858f9127735cadd82f67e06c24dbc4"
      },
      "options": {},
      "expected": {
        "data": [
          "a3b147dbe4a85579fc4b5a1811e76620560e07267e62b9a0d6858f9127735cadd82f67e06c24dbc4"
        ],
        "output": "OP_RETURN a3b147dbe4a85579fc4b5a1811e76620560e07267e62b9a0d6858f9127735cadd82f67e06c24dbc4",
        "input": null,
        "witness": null
      }
    }
```



