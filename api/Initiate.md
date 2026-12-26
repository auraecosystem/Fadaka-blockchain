# Account Transfer

> For the complete documentation index, see [llms.txt](/pro-api-docs/v2.0/llms.txt).

> Get transfer data of an account

## Notes

- This is a PRO endpoint from Solscan API V2.

## Endpoint Information

- Category: `Account APIs`
- Method: `GET`
- Route name: `/v2-account-transfer`
- Reference route: `/reference//v2-account-transfer`
- Markdown route: `/reference//v2-account-transfer.md`
- API URL: `https://pro-api.solscan.io/v2.0/account/transfer`

### Query Parameters

### `address`

- Type: `string`
- Required: Yes
- Description: Solana wallet address


### `activity_type`

- Type: `array`
- Required: No
- Description: Type of transfer
- Allowed values: `ACTIVITY_SPL_TRANSFER`, `ACTIVITY_SPL_BURN`, `ACTIVITY_SPL_MINT`, `ACTIVITY_SPL_CREATE_ACCOUNT`, `ACTIVITY_SPL_CLOSE_ACCOUNT`, `ACTIVITY_SPL_TOKEN_WITHDRAW_STAKE`, `ACTIVITY_SPL_TOKEN_SPLIT_STAKE`, `ACTIVITY_SPL_TOKEN_MERGE_STAKE`, `ACTIVITY_SPL_VOTE_WITHDRAW`, `ACTIVITY_SPL_SET_OWNER_AUTHORITY`, `ACTIVITY_SPL_WITHDRAW_FROM_NONCE`, `ACTIVITY_SPL_WITHDRAW_EXCESS_LAMPORTS`, `ACTIVITY_SPL_UNWRAP_LAMPORTS`, `ACTIVITY_SPL_STAKE_MOVE_LAMPORTS`, `ACTIVITY_SPL_STAKE_MOVE_STAKE`


### `token_account`

- Type: `string`
- Required: No
- Description: Filter transfers for a specific token account in the wallet


### `from`

- Type: `string`
- Required: No
- Description: Filter transfers sent from the given address(es). Comma-separated, max 5. Example: ?from=address1,address2


### `exclude_from`

- Type: `string`
- Required: No
- Description: Filter transfers not sent from the given address(es). Comma-separated, max 5. Example: ?exclude_from=address1,address2


### `to`

- Type: `string`
- Required: No
- Description: Filter transfers sent to the given address(es). Comma-separated, max 5. Example: ?to=address1,address2


### `exclude_to`

- Type: `string`
- Required: No
- Description: Filter transfers not sent to the given address(es). Comma-separated, max 5. Example: ?exclude_to=address1,address2


### `token`

- Type: `string`
- Required: No
- Description: Filter by token address. For native SOL transfers, use So11111111111111111111111111111111111111111. You can filter by multiple addresses by separating them with commas. Example: ?token=address1,address2. Maximum 5 addresses


### `amount`

- Type: `array`
- Required: No
- Description: Filter by amount range for a specific token. Example: ?amount[]=1&amount[]=2&token=So11111111111111111111111111111111111111112


### `from_time`

- Type: `number`
- Required: No
- Description: Filter by time range (Unix timestamp in seconds). Example: ?from_time=1720153259&to_time=1720153276


### `to_time`

- Type: `number`
- Required: No
- Description: Filter by time range (Unix timestamp in seconds). Example: ?from_time=1720153259&to_time=1720153276


### `exclude_amount_zero`

- Type: `boolean`
- Required: No
- Description: Exclude transfers with zero amount


### `flow`

- Type: `string`
- Required: No
- Description: Filter by transfer direction: in or out
- Allowed values: `in`, `out`


### `value`

- Type: `array`
- Required: No
- Description: Filter by value range (USD). Example: ?value[]=1&value[]=10


### `page`

- Type: `number`
- Required: No
- Default: `1`
- Description: Page number for pagination


### `page_size`

- Type: `number`
- Required: No
- Default: `10`
- Description: Number of items per page
- Allowed values: `10`, `20`, `30`, `40`, `60`, `100`


### `sort_by`

- Type: `string`
- Required: No
- Default: `block_time`
- Description: Field to sort by
- Allowed values: `block_time`


### `sort_order`

- Type: `string`
- Required: No
- Default: `desc`
- Description: Sort order
- Allowed values: `asc`, `desc`


### `block_time`

- Type: `array`
- Required: No
- Description: Filter by block time range (Unix timestamp in seconds). Example: ?block_time[]=1720153259&block_time[]=1720153276
- Deprecated: Yes


## Request Example

```bash
curl --request GET \
  --url 'https://pro-api.solscan.io/v2.0/account/transfer?address=YOUR_ADDRESS&activity_type=ACTIVITY_SPL_TRANSFER&token_account=YOUR_TOKEN_ACCOUNT&from=YOUR_FROM&exclude_from=YOUR_EXCLUDE_FROM&to=YOUR_TO&exclude_to=YOUR_EXCLUDE_TO&token=YOUR_TOKEN&amount=value1%2Cvalue2&from_time=1&to_time=1&exclude_amount_zero=true&flow=in&value=value1%2Cvalue2&page=1&page_size=10&sort_by=block_time&sort_order=desc&block_time=value1%2Cvalue2' \
  --header 'token: YOUR_API_KEY'
```
## Response Example

```json
{
  "success": true,
  "data": [
    {
      "block_id": 275794898,
      "trans_id": "4AU5ShM99Db1yXr72jukaUNSJTnJtp76zt6CdL9ghatA3N4HYU9jaHre2HsHqWcKipKCD3MenvdShPsRrAU6CC4f",
      "block_time": 1720171655,
      "time": "2024-07-05T09:27:35.000Z",
      "activity_type": "ACTIVITY_SPL_TRANSFER",
      "from_address": "5Q544fKrFoe6tsEbD7S8EmxGTJYAKtTVhAW5Q5pge4j1",
      "to_address": "6U91aKa8pmMxkJwBCfPTmUEfZi6dHe7DcFq2ALvB2tbB",
      "token_address": "So11111111111111111111111111111111111111112",
      "token_decimals": 9,
      "amount": 1587870559,
      "flow": "in"
    }
  ]
}
```
## Response Details

### 200 OK

#### Schema
```json
{
  "type": "object",
  "properties": {
    "success": {
      "type": "boolean",
      "description": "Request status"
    },
    "data": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "block_id": {
            "type": "number",
            "description": "Slot Number of activity"
          },
          "trans_id": {
            "type": "string",
            "description": "Transaction hash or signature"
          },
          "block_time": {
            "type": "number",
            "description": "Unix timestamp of the slot"
          },
          "time": {
            "type": "string",
            "description": "Time of the slot"
          },
          "activity_type": {
            "type": "string",
            "description": "Type of transfer",
            "enum": [
              "ACTIVITY_SPL_TRANSFER",
              "ACTIVITY_SPL_BURN",
              "ACTIVITY_SPL_MINT",
              "ACTIVITY_SPL_CREATE_ACCOUNT",
              "ACTIVITY_SPL_CLOSE_ACCOUNT",
              "ACTIVITY_SPL_TOKEN_WITHDRAW_STAKE",
              "ACTIVITY_SPL_TOKEN_SPLIT_STAKE",
              "ACTIVITY_SPL_TOKEN_MERGE_STAKE",
              "ACTIVITY_SPL_VOTE_WITHDRAW",
              "ACTIVITY_SPL_SET_OWNER_AUTHORITY",
              "ACTIVITY_SPL_WITHDRAW_FROM_NONCE",
              "ACTIVITY_SPL_WITHDRAW_EXCESS_LAMPORTS",
              "ACTIVITY_SPL_UNWRAP_LAMPORTS",
              "ACTIVITY_SPL_STAKE_MOVE_LAMPORTS",
              "ACTIVITY_SPL_STAKE_MOVE_STAKE"
            ]
          },
          "from_address": {
            "type": "string",
            "description": "Source address"
          },
          "from_token_account": {
            "type": "string",
            "description": "Source token account address"
          },
          "to_address": {
            "type": "string",
            "description": "Destination address"
          },
          "to_token_account": {
            "type": "string",
            "description": "Destination token account address"
          },
          "token_address": {
            "type": "string",
            "description": "Token address"
          },
          "token_decimals": {
            "type": "number",
            "description": "Decimal of token address"
          },
          "amount": {
            "type": "number",
            "description": "Transfer amount (divide by 10^token_decimals for actual amount)"
          },
          "flow": {
            "type": "string",
            "description": "Transfer direction",
            "enum": [
              "in",
              "out"
            ]
          }
        }
      }
    }
  },
  "example": {
    "success": true,
    "data": [
      {
        "block_id": 275794898,
        "trans_id": "4AU5ShM99Db1yXr72jukaUNSJTnJtp76zt6CdL9ghatA3N4HYU9jaHre2HsHqWcKipKCD3MenvdShPsRrAU6CC4f",
        "block_time": 1720171655,
        "time": "2024-07-05T09:27:35.000Z",
        "activity_type": "ACTIVITY_SPL_TRANSFER",
        "from_address": "5Q544fKrFoe6tsEbD7S8EmxGTJYAKtTVhAW5Q5pge4j1",
        "to_address": "6U91aKa8pmMxkJwBCfPTmUEfZi6dHe7DcFq2ALvB2tbB",
        "token_address": "So11111111111111111111111111111111111111112",
        "token_decimals": 9,
        "amount": 1587870559,
        "flow": "in"
      }
    ]
  }
}
```

#### Example
```json
{
  "success": true,
  "data": [
    {
      "block_id": 275794898,
      "trans_id": "4AU5ShM99Db1yXr72jukaUNSJTnJtp76zt6CdL9ghatA3N4HYU9jaHre2HsHqWcKipKCD3MenvdShPsRrAU6CC4f",
      "block_time": 1720171655,
      "time": "2024-07-05T09:27:35.000Z",
      "activity_type": "ACTIVITY_SPL_TRANSFER",
      "from_address": "5Q544fKrFoe6tsEbD7S8EmxGTJYAKtTVhAW5Q5pge4j1",
      "to_address": "6U91aKa8pmMxkJwBCfPTmUEfZi6dHe7DcFq2ALvB2tbB",
      "token_address": "So11111111111111111111111111111111111111112",
      "token_decimals": 9,
      "amount": 1587870559,
      "flow": "in"
    }
  ]
}
```

### 400 Bad Request

#### Schema
```json
{
  "type": "object",
  "properties": {
    "success": {
      "type": "boolean",
      "description": "Request status"
    },
    "errors": {
      "type": "object",
      "properties": {
        "code": {
          "type": "number",
          "description": "Error code"
        },
        "message": {
          "type": "string",
          "description": "Error description"
        }
      }
    }
  },
  "example": {
    "success": false,
    "errors": {
      "code": 1100,
      "message": "Validation Error: Address [TmUEfZi6dHe7DcFq2ALvB2tbB] is invalid"
    }
  }
}
```

#### Example
```json
{
  "success": false,
  "errors": {
    "code": 1100,
    "message": "Validation Error: Address [TmUEfZi6dHe7DcFq2ALvB2tbB] is invalid"
  }
}
```

### 401 Authentication failed

#### Schema
```json
{
  "type": "object",
  "properties": {
    "success": {
      "type": "boolean",
      "description": "Request status"
    },
    "errors": {
      "type": "object",
      "properties": {
        "code": {
          "type": "number",
          "description": "Error code"
        },
        "message": {
          "type": "string",
          "description": "Error message"
        }
      }
    }
  },
  "example": {
    "success": false,
    "errors": {
      "code": 401,
      "message": "Token is invalid"
    }
  }
}
```

#### Example
```json
{
  "success": false,
  "errors": {
    "code": 401,
    "message": "Token is invalid"
  }
}
```

### 429 Too Many Requests

#### Schema
```json
{
  "type": "object",
  "properties": {
    "success": {
      "type": "boolean",
      "description": "Request status"
    },
    "errors": {
      "type": "object",
      "properties": {
        "code": {
          "type": "number",
          "description": "Error code"
        },
        "message": {
          "type": "string",
          "description": "Error message"
        }
      }
    }
  },
  "example": {
    "success": false,
    "errors": {
      "code": 429,
      "message": "Too many requests, please try again later."
    }
  }
}
```

#### Example
```json
{
  "success": false,
  "errors": {
    "code": 429,
    "message": "Too many requests, please try again later."
  }
}
```

### 500 Internal Server Error

#### Schema
```json
{
  "type": "object",
  "properties": {
    "success": {
      "type": "boolean",
      "description": "Request status"
    },
    "errors": {
      "type": "object",
      "properties": {
        "code": {
          "type": "number",
          "description": "Error code"
        },
        "message": {
          "type": "string",
          "description": "Error message"
        }
      }
    }
  },
  "example": {
    "success": false,
    "errors": {
      "code": 500,
      "message": "Internal Server Error"
    }
  }
}
```

#### Example
```json
{
  "success": false,
  "errors": {
    "code": 500,
    "message": "Internal Server Error"
  }
}
```
