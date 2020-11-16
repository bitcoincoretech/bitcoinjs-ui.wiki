## Payment Overview

![image](https://user-images.githubusercontent.com/65119838/99268258-96963d80-282d-11eb-9736-06b7f6d358fb.png)


## Embed

### Test 1 (provide output script)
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

![image](https://user-images.githubusercontent.com/65119838/99268517-f0970300-282d-11eb-85e2-334ce4e370cc.png)

### Test 2 (provide one data entry)

```
    {
      "description": "output from data",
      "arguments": {
        "data": [
          "a3b147dbe4a85579fc4b5a1811e76620560e07267e62b9a0d6858f9127735cadd82f67e06c24dbc4"
        ]
      },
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

![image](https://user-images.githubusercontent.com/65119838/99269306-e32e4880-282e-11eb-83c9-b8e01138d7aa.png)

### Test 3 (output script and data entry do not match)

```
    {
      "description": "Return value and data do not match",
      "exception": "Data mismatch",
      "options": {},
      "arguments": {
        "output": "OP_RETURN a3b147dbe4a85579fc4b5a1811e76620560e07267e62b9a0d6858f9127735cadd82f67e06c24dbc4",
        "data": [
          "a3b147dbe4a85579fc4b5a1855555555555555555555555555555555555555555555555555555555"
        ]
      }
    }

```


![image](https://user-images.githubusercontent.com/65119838/99270743-5df76380-282f-11eb-81c0-a7e5b917df33.png)

