#### Testing Klarna

[Klarna Test Environment](https://docs.klarna.com/resources/test-environment/)

##### SHF Test Environmentals:

 - SHF_KLARNA_CHECKOUT_URL = 'https://api.playground.klarna.com/checkout/v3/orders/'
 - SHF_KLARNA_ORDER_MGMT_URL = 'https://api.playground.klarna.com/ordermanagement/v1/orders/'
 - SHF_KLARNA_API_AUTH_USERNAME_DEV = 'PK37529_9397d245f192'
 - SHF_KLARNA_API_AUTH_PASSWORD_DEV = 'oQDZtwYlJIqVRi1R'

#### Notes

1. Test account - are emails sent?

From Klarna support, April 11, 2021:

```
Hi Patrick, 
​
The test account is just a dummy account and no emails would be issued with it.
​
For more information please check out - https://developers.klarna.com/documentation/testing-environment/

Wishing you a pleasant day ahead. 

Kind regards, 
 
Peter K
Merchant Support
```

2. The checkout page presents these payment options by default:

- Credit cards (visa, MasterCard)
- BankID
- Klarna

* We could add ["external payment options"](https://developers.klarna.com/documentation/klarna-checkout/in-depth/external-payment-methods/) to this - but then we're responsible for managing the order process, so more complexity for us.  Do we want to explore that? - **No, no need**
* Is "BankID" the same as Swish?  I don't think so.  Anyway, I did find this reference for a possible future Swish option(?): https://www.swish.nu/newsroom/news/klarna-bank-connects-to-swish
I think there is a switch to switch on, but the org still has not gotten Swish handel, thus **not relevant**

3. After the payment has been acknowledged by us, there is a final step to make sure the payment flows to SHF:

> In order to finalize the payment, and initiate the payout to you, you need to capture the order after you have shipped it to the consumer. You can either use our APIs for 
managing orders, or you can perform this action manually each time in our Merchant Portal.

Do you want to complete the "capture order" (their term for this) in the Merchant Portal, or should we do this in the app? **In the app **if possible, less admin 