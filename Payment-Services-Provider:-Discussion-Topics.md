## Useful Background Links:
- https://en.wikipedia.org/wiki/List_of_online_payment_service_providers
- https://www.ecommercewiki.org/Online_Payments 
- https://medium.com/@etiennebr/swish-the-secret-swedish-fintech-payment-company-created-by-nordic-banks-and-used-by-50-of-swedes-cfcf06f59d6f

---

## Questions that SHF Needs to Answer
- What are the different payment options to offer in priority order ?  (ex: Swish, ....? )
- Does SHF already have a Merchant Bank?  (A "merchant bank" handles the exchange/reconciliation of funds between the customer's "issuing bank" (e.g. Swish or a credit card) )

---

## Provider: HIPS AB (hips.com/se)

### Useful Links
- https://hips.com/se/docs
- https://static.hips.com/doc/api/index.html?shell#introduction
- Usage pricing: https://hips.com/se/pricing

### Business
Topic | Discussion Notes
--- | ---
Why should we choose you? |  Fast moving, all clients treated the same, 24/7/365 support, cause they small company they are able to charge less on fees
How long have you been in business? | Start up, in a piolet phase, but are reliable and ready to board clients,
Are you currently profitable? They have capital from the sale of old Sand Port
^^ If not, when do you project that will occur? |  In 2 weeks they transform out of piolet phase
How many customers do you have?  a few clients that are paying but helping in the 
^^ How many in "test" and "production" phases? |
Please provide customer references that we can talk with |
How many employees?  9
^^ How many in development, customer support, other? |  2 Full-Time, Dev & 3 Outsourced Dev, 2 Finance CFO & Controler, Sales 3 guys


### Support

Topic | Discussion Notes
--- | ---
What are the ways that support is provided? (e.g. phone, email, etc.) | Email, Facebook, Support Channel & Phone is dedicated support time in SV time
Is there a charge for support?  (If so, what are the costs and limits.) | No Charge
What is the expected response time for acknowledging a support question/request? | with in 24 hours
What is the expected response time for an answer to a support question/request? | It depends on the question or kind of support needed




### Product
Topic | Discussion Notes
--- | ---
What are all of the current payment options you offer?  (E.g. Swish, Paypal, other on-line/mobile payment Debit services,  bank transfers (which banks?), Credit cards (which cards?), pre-paid cards,  etc.) | Every Card that is available in Sweden eg. Visa, Invoice pay later - credit check on customers pay the customer immediately. Use relays for now, PayPal, Swish Hamdel must be activated, no need for a merchant account 
Please provide an overview of payment processing. | Option 1: API has to be PCI certified, fewer than 1mil transactions. Options 2: Hips JS connects to a form, sends the card No. directly to Hips server, replaces card No. with a token not seen on the front of the site. Option 3: Hips JS Recommended creating a checkout easy to integrate, if you add payment methods later it will automatically be there, this does not need PCI compliance,
The website refers to "PCI-free" and "PCI-required".  Please explain. | PCI-required means transmit or store the Card Number, need to be certified.
What are limitations of "Checkout"? |
Why might we want to use _HIPS.js_? |
Why might we want to use _Payment API_? | Recommended using Option 3 as above
How do you manage security in processing? |
What are your fraud prevention measures? |
Do you have a recent security audit you can share? |
What customer data do you store, and for how long? |
^^ How do you manage stored data security? |
How do we access completed transaction data? |
Please explain the cost structure. |
Do you handle recurring payments? |
What other kinds of payment schedules or features do you apply other than a single, one-time payment? |
How are refunds ("chargebacks") handled? |
Which currencies are accepted? |



### Development Support
Topic | Discussion Notes
--- | ---
How do we get access to development docs? |
^^ Available in English? |
What language(s) does your API support? |
What are your support SLA terms? |
What kind of development support do you provide? (free?  cost?) |