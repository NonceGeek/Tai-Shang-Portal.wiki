## 1 Get Contracts

**接口描述:** 拿到该App所拥有的合约信息

**Path:** `welight/api/v1/contracts`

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

**Mock URL:**

https://1a7a8fe3-01de-42fc-ba79-cdb9d4c42734.mock.pstmn.io/api/v1/contracts?app_id=1&secret_key=fff

## 2 Func

**接口描述:** 调取合约函数。

**Path:** `welight/api/v1/func`

**Method:** Post

**Params:** `appid`, `secret_key`

**Data:** 

```json
{
    "contract_id": 1, # 合约id
    "func": "newEvidence", # 函数名称
    "params": {
        "signer": "0x085154d302b49577252c17c9fd7fad354347b596", # 签名人，如果是存证合约，签名人是`init_params`中的人
        "evidence": [payload] # 存证内容
    }
}
```

**Successful Response:**

```json
{
    "result": {
        "contract_id": 1,
        "description": null,
        "id": 10,
        "inserted_at": "2021-02-27T02:09:04",
        "key": "0x65f702f98b05b96a47d40e7582a618fa15cc5dbd",
        "owners": [
            "0x085154d302b49577252c17c9fd7fad354347b596"
        ],
        "signers": [
            "0x085154d302b49577252c17c9fd7fad354347b596"
        ],
        "tx_id": "0x855f072a0eae73e89352d91db62c4d1eed16dc57361c3b28a8b1c807faae0951",
        "updated_at": "2021-02-27T02:09:04",
        "value": "{}"
    },
    "error_code": 0,
    "error_msg": "success"
}
```

**Mock URL:**

https://1a7a8fe3-01de-42fc-ba79-cdb9d4c42734.mock.pstmn.io/api/v1/func?app_id=1&secret_key=fff

**附:** 

Payload 建议：

[Payload 建议](https://github.com/WeLightProject/WeLight-Basic-Info/blob/main/%E5%BE%AE%E8%8A%92%E9%93%BE%E5%AD%98%E8%AF%81%E8%A7%84%E5%88%99%E8%AE%BE%E8%AE%A1.md)

## 3 Create Weid

**接口描述:** 调取合约函数。

**Path:** `welight/api/v1/weid/create`

**Method:** Post

**Params:** `appid`, `secret_key`

**Data:** 

```json
{
    "chain_id": 1 # 链ID
}
```

**Successful Response:**

```json
{
    "error_code": 0,
    "error_msg": "success",
    "result": "did:weid:1:0x5e84ce01a3ecfb012e06b93d732eb4e1df047754"
}
```

**Mock URL:**
https://1a7a8fe3-01de-42fc-ba79-cdb9d4c42734.mock.pstmn.io/api/v1/weid/create?app_id=1&secret_key=fff