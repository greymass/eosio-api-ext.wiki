# API Request/Response Examples

- [/v1/chain/get_accounts](#get_accounts)
- [/v1/chain/get_currency_balances](#get_currency_balances)
- [/v1/api/get_available_endpoints](#get_available_endpoints)

---

## /v1/chain (chain api extensions)

### get_accounts

Wrapper for multiple `get_account` method calls, default limited to 20 accounts at a time.

**Request**

```
curl https://eos.greymass.com/v1/chain/get_accounts -d '{"accounts": ["developjesta","solveforanyx"]}'
```

**Response**

```
[
  {"account_name": "developjesta", "head_block_num": 27820743, "head_block_time": "2018-11-19T21:35:11.500", "privileged": false, "last_code_update": "1970-01-01T00:00:00.000", "created": "2018-07-26T04:04:21.500", "core_liquid_balance": "0.5537 EOS", "ram_quota": 13992, "net_weight": 2501, "cpu_weight": 30000, "net_limit": {"used": 121, "available": 188478, "max": 188599}, "cpu_limit": {"used": 379, "available": 182783, "max": 183162}, "ram_usage": 4559, "permissions": [{"perm_name": "active", "parent": "owner", "required_auth": {"threshold": 1, "keys": [{"key": "EOS7yiU4RkY2vUb2pvHxP7B1qcVv9NRbjy4fRmiGUNXQ8iG91R7qN", "weight": 1}], "accounts": [], "waits": []}}, {"perm_name": "owner", "parent": "", "required_auth": {"threshold": 1, "keys": [{"key": "EOS6RWZ1CmDL4B6LdixuertnzxcRuUDac3NQspJEvMnebGcUwhvfX", "weight": 1}], "accounts": [], "waits": []}}], "total_resources": {"owner": "developjesta", "net_weight": "0.2501 EOS", "cpu_weight": "3.0000 EOS", "ram_bytes": 12592}, "self_delegated_bandwidth": {"from": "developjesta", "to": "developjesta", "net_weight": "0.2501 EOS", "cpu_weight": "3.0000 EOS"}, "refund_request": null, "voter_info": {"owner": "developjesta", "proxy": "lukeeosproxy", "producers": [], "staked": 32501, "last_vote_weight": "15730133593.31420135498046875", "proxied_vote_weight": "0.00000000000000000", "is_proxy": 0}}, 
  {"account_name": "solveforanyx", "head_block_num": 27820743, "head_block_time": "2018-11-19T21:35:11.500", "privileged": false, "last_code_update": "1970-01-01T00:00:00.000", "created": "2018-06-11T08:22:08.000", "core_liquid_balance": "0.0036 EOS", "ram_quota": 9550, "net_weight": 10101, "cpu_weight": 10251, "net_limit": {"used": 129, "available": 761582, "max": 761711}, "cpu_limit": {"used": 247, "available": 62339, "max": 62586}, "ram_usage": 5856, "permissions": [{"perm_name": "active", "parent": "owner", "required_auth": {"threshold": 1, "keys": [{"key": "EOS669xxGK5myYajDGq7qGmwsvPpbEFj17bevyC2pWCU6RGxhxL8W", "weight": 1}], "accounts": [], "waits": []}}, {"perm_name": "owner", "parent": "", "required_auth": {"threshold": 1, "keys": [{"key": "EOS5BSogfopbfp1mWpHkVGHrr82weHWH2o6P8EhxPHKqv5VqT1Vce", "weight": 1}], "accounts": [], "waits": []}}], "total_resources": {"owner": "solveforanyx", "net_weight": "1.0101 EOS", "cpu_weight": "1.0251 EOS", "ram_bytes": 8150}, "self_delegated_bandwidth": {"from": "solveforanyx", "to": "solveforanyx", "net_weight": "0.0001 EOS", "cpu_weight": "0.0001 EOS"}, "refund_request": null, "voter_info": {"owner": "solveforanyx", "proxy": "", "producers": ["teamgreymass"], "staked": 2, "last_vote_weight": "187394749398.19927978515625000", "proxied_vote_weight": "187393755266.87161254882812500", "is_proxy": 1}}
]
```

### get_currency_balances

Retrieves a set of token  balances for an account, based on the tokens contained within the `customtokens` smart contract.

**Request**

```
curl https://eos.greymass.com/v1/chain/get_currency_balances -d '{"account":"developjesta"}'
```

**Response**

```
[{"amount": "0.5537", "code": "eosio.token", "symbol": "EOS"}, {"amount": "0.5006", "code": "ednazztokens", "symbol": "EDNA"}, {"amount": "99.9998", "code": "trybenetwork", "symbol": "TRYBE"}, {"amount": "0.8510", "code": "hirevibeshvt", "symbol": "HVT"}, {"amount": "0.0000", "code": "infinicoinio", "symbol": "INF"}, {"amount": "550.0000", "code": "oo1122334455", "symbol": "IPOS"}, {"amount": "8.9904", "code": "publytoken11", "symbol": "PUB"}, {"amount": "31", "code": "zkstokensr4u", "symbol": "ZKS"}]
```

#### Optional Secondary Parameter: `tokens`

Specifying a secondary parameter of `tokens` will allow the retrieval of a set list of tokens. These tokens must be formatted as `contract_account:token_symbol`.

**Request**

```
curl https://eos.greymass.com/v1/chain/get_currency_balances -d '{"account":"developjesta", "tokens": ["eosio.token:EOS", "trybenetwork:TRYBE"]}'
```

**Response**

```
[{"amount": "0.5537", "code": "eosio.token", "symbol": "EOS"}, {"amount": "99.9998", "code": "trybenetwork", "symbol": "TRYBE"}]
```

---

## /v1/api (api metadata)

A series of API methods to retrieve information about the API itself.

### get_available_endpoints

Retrieves the API methods that are responding from this endpoint.

**Request**

```
curl https://eos.greymass.com/v1/api/get_available_endpoints
```

**Response**

```
{
  "/v1/chain/get_info": true,
  "/v1/chain/get_block": true,
  "/v1/chain/get_block_header_state": true,
  "/v1/chain/get_account": true,
  "/v1/chain/get_abi": true,
  "/v1/chain/get_code": false,
  "/v1/chain/get_raw_code_and_abi": true,
  "/v1/chain/get_table_rows": true,
  "/v1/chain/get_currency_balance": true,
  "/v1/chain/abi_json_to_bin": true,
  "/v1/chain/abi_bin_to_json": true,
  "/v1/chain/get_required_keys": true,
  "/v1/chain/get_currency_stats": true,
  "/v1/chain/get_producers": true,
  "/v1/history/get_actions": true,
  "/v1/history/get_transaction": true,
  "/v1/history/get_key_accounts": true,
  "/v1/history/get_controlled_accounts": true
}
```