### Unique address Invoice Creation


  <details open>
  <summary>
  </summary>

Type `POST`


```
/api/v1/merchant/generate_nolimit_invoice
```

**Request Parameters:**

Name | Type | Mandatory | Description
------------ | ------------ | ------------ | ------------
currency | STRING | YES | Currency ticker to payment ( USDT / USD / EUR / BTC ) 
payment_method | STRING | NO | Default for coins - basic, Default for tokens - ERC, Can be for tokens: BSC, TRX
success_url | STRING | YES | URL for redirecting user in success case of payment
error_url | STRING | YES | URL for redirecting user in unsuccessful case of payment
amount | STRING | YES | Expected amount of replenishment
nonce | STRING | YES | Timestamp equal parameter for request quantity regulation (1 per second)
order_number | STRING | NO | Custom field for identify internal platform payments
callback_url | STRING | NO | URL for receiving CallBack of invoice status

**Request:**


```javascript
{
      "currency":"USDT",
      "payment_method":"TRX", 
      "success_url":"http://yoursite.com/success",
      "error_url":"http://yoursite.com/error",
      "callback_url":"https://yoursite.com/envirement",
      "amount":"10",
      "order_number":"ID_10",
      "nonce":"microtime(true)*1000",
}

```

**Response Parameters:**

Name | Type  | Description
------------ |  ------------ | ------------
invoice | STRING  | Platform Internal invoice ID
redirect_link | STRING | URL to page of payment 
callback_url | STRING  | URL for receiving CallBack of invoice status
currency | STRING  | Currency ticker to payment ( USDT / USD / EUR / BTC ) 
payment_method | STRING  | Default for coins - basic, Default for tokens - ERC, Can be for tokens: BSC, TRX
amount | STRING  | Expected amount of replenishment
success_url | STRING  | URL for redirecting user in success case of payment
error_url | STRING  | URL for redirecting user in unsuccessful case of payment
order_number | STRING  | Custom field for identify internal platform payments



**Response:**
```javascript
{
    "success":"1"
    "message"
    "result":"Array"
        {
            "invoice":"9192b8ab-8582-4704-a48c-bd2cfcd08018",
            "redirect_link":"https://coinsbit.io/merchant/9192b8ab-8582-4704-a48c-bd2cfcd08018",
            "callback_url":"https://yoursite.com//werwer",
            "currency":"USDT",
            "payment_method:"TRX",
            "amount":"10",
            "success_url":"http://buy.ru",
            "error_url":"http://buy.ru",
            "order_number":"ID_10",
        }

    "code":"200"
}
```

</details>
