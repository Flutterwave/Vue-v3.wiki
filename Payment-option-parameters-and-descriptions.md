## Overview
There are a couple of parameters that can be specified when utilizing either the in-built component or the global methods to generate a payment modal to collect payment from your users. This section describes them:

| Parameter  | Required? | Description |
| ------------- | ------------- | ------------- |
| public_key  | True  | Your public API key |
| tx_ref  | True  | Your transaction reference. This MUST be unique for every transaction |
| amount  | True  | Amount to charge the customer (eg. `100`) |
| currency  | False  | currency to charge in. Defaults to `NGN` |
| payment_options  | True  | This specifies the payment options to be displayed (eg. `card`, `mobilemoney`, `ussd`, etc.) |
| payment_plan  | False  | This is the payment plan ID used for [recurring payments](https://github.com/Flutterwave/Vue-v3/wiki/Recurring-Payments) |
| redirect_url  | False  | The URL to redirect to when a transaction is completed. This is useful for 3DSecure payments, so that we can redirect your customer back to a custom page you want to show them  |
| customer  | True  | This is an object that can contain your customer details: (eg. `customer: { email: "user@example.com", phonenumber: "08012345678", name: "Takeshi Kovacs" }`) |
| subaccounts  | False  | This is an array of objects containing the subaccount IDs to split the payment into. Check out our [Split Payments page](https://github.com/Flutterwave/Vue-v3/wiki/Split-Payments) for more info |
| meta  | False  | This is an object that helps you include additional payment information to your request (eg. `{consumer_id: 23, consumer_mac: "92a3-912ba-1192a" }`) |
|  customizations | True  | This is an object that contains `title`, `logo`, and `description` you want to display on the modal (eg. `customizations: {title: "Pied Piper Payments", description: "Middleout isn't free. Pay the price", logo: "https://assets.piedpiper.com/logo.png" }` |
| callback (function)  | False  | This is the function that runs after payment is completed  |
| onclose (function)  | False  | This is the function that runs after payment modal is closed  |