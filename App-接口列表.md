## 1 Get Contracts

**接口描述:** 拿到该App所拥有的合约信息

**Path:** `/api/v1/contracts`

**Method:** GET

**Params:** `appid`, `secret_key`

**Successful Response:**

```json
[
    {
        "description": "柏链存证合约", # 合约描述
        "events": [ # 合约事件
            {
                "args": [
                    {
                        "indexed": false,
                        "name": "evi",
                        "type": "string"
                    }
                ],
                "name": "addSignaturesEvent"
            }
        ],
        "funcs": [ # 合约函数
            {
                "inputs": [],
                "name": "getEvidence",
                "outputs": [
                    {
                        "indexed": null,
                        "name": "",
                        "type": "string"
                    },
                    {
                        "indexed": null,
                        "name": "",
                        "type": "address[]"
                    },
                    {
                        "indexed": null,
                        "name": "",
                        "type": "address[]"
                    }
                ]
            }
        ],
        "id": 1, # 合约id
        "init_params": { # 合约初始值
            "evidenceSigners": [
                "0x085154d302b49577252c17c9fd7fad354347b596"
            ]
        },
        "type": "Evidence" # 合约类型
    }
]
```