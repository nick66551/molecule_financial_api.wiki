## API document

<details>
<summary>[Get] Convert </summary>

```
https://api.exchangeratesapi.io/v1/convert
    ? from = EUR
    & to = USD
    & amount = 25
```
#### Request Parameters:
Parameter | Description  |
--------------|:-----:|
`from`    | [required] The three-letter currency code of the currency you would like to convert from, only support `EUR` |
`to`    | [required] The three-letter currency code of the currency you would like to convert to, you can refer [concurrency valid list](https://github.com/nick66551/molecule_financial_api/wiki/Concurrency-valid-list)|
`amount`  | [required] The amount to be converted. |

#### API Response
```json
{
    "success": true,
    "query": {
        "from": "EUR",
        "to": "USD",
        "amount": 25
    },
    "info": {
        "timestamp": 1519328414,
        "rate": 1.1
    },
    "date": "2021-02-22"
    "result": 27.5
}
```

#### Response Objects:
Parameter | Description  |
--------------|:-----:|
`success`    | Returns true or false depending on whether or not your API request has succeeded. |
`query` > `from`    | Returns the three-letter currency code of the currency converted from.|
`query` > `to`  | Returns the three-letter currency code of the currency converted to. |
`query` > `amount`  | Returns the amount that is converted. |
`info` > `timestamp`  | Returns the exact date and time (UNIX time stamp) the given exchange rare was collected. |
`info` > `rate`  | Returns the exchange rate used for your conversion. |
`date` | Returns the date (format YYYY-MM-DD) the given exchange rate data was collected. |
`result` | Returns your conversion result.

</details>
