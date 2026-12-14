---
title: "Platform token sharing for Cards"
slug: "platform-token-sharing-cards"
description: "Learn how Xendit token sharing lets shoppers reuse saved cards across XenPlatform master and sub-accounts, including eligibility, consent, activation, and limits."
tags: ["Payment Tokens", "Token Sharing"]
updated: 2026-12-14T06:39:10Z
published: 2026-12-14T06:39:10Z
canonical: "https://docs.xendit.co/docs/platform-token-sharing-cards"
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.xendit.co/llms.txt
> Use this file to discover all available pages before exploring further.

# Platform token sharing for Cards

Token sharing lets a shopper save a card once and use it across the accounts of your XenPlatform, without entering the card again.

> **Note:** Token sharing implementation require accounts to be under Xenplatform relationship. No changes to the current Xenplatform API integration. Learn more about Xenplatform in the documentation [here](/v1/docs/xenplatform-overview)

## What is token sharing?

When an end user saves a card, Xendit creates a payment token for that card. Normally, only the account that created the token can use it.

With token sharing turned on, a token created by one account in your platform can also be used to pay on other accounts in the same platform. This works in any direction:

| Token created by | Can be used by |
| --- | --- |
| Master account | Sub-accounts |
| Sub-account | Master account |
| Sub-account | Other sub-accounts under the same master account and operated by master account api key |

**Example**

A food-ordering platform has many restaurants as sub-accounts. A customer saves a card while paying at Restaurant A. Later, the customer orders from Restaurant B on the same platform and pays with the saved card, without entering the card details again.

**Example Shopper Journey**

This example uses a platform with two restaurants as sub-accounts, Restaurant A and Restaurant B. The same journey works in any direction: master to sub-account, sub-account to master, or one sub-account to another.

| Step | What the shopper does | What happens behind the scenes |
| --- | --- | --- |
| 1. Pays at Restaurant A | Enters their card details. Sees the terms saying the saved card can be used with other merchants on the platform, agrees, and chooses to save the card. | The card is saved and a token is created under Restaurant A's account. |
| 2. Completes the payment | Finishes the payment, including any authentication the card needs. | The payment is processed as usual. |
| 3. Returns to order from Restaurant B | Opens Restaurant B on the same platform and sees their saved card, for example "Visa ending 1234". | Your platform shows the saved card, using the token created earlier. |
| 4. Chooses the saved card | Selects the saved card and confirms the order. They don't enter the card number again. | Your platform creates the payment using the shared token. |
| 5. Gets the result | Sees the payment confirmation. | The payment is recorded under Restaurant B's account. |

## Example on Payment Request API

**Master account creates a token**

```
curl --location 'https://api.xendit.co/v3/payment_tokens' \
--header 'API-VERSION: 2024-11-11' \
--data-raw '{
    "channel_code": "CARDS",
    "country": "ID",
    "currency": "IDR",
    "reference_id": "session-test-response-pt-1795157909",
    "channel_properties": {
        "card_details": {
            "card_number": "4000000000001091",
            "expiry_year": "2030",
            "expiry_month": "04",
            "cardholder_first_name": "John",
            "cardholder_last_name": "Suminto",
            "cardholder_email": "john.snow@gmail.com",
            "cardholder_phone_number": "+6285210135600",
            "cvn": "123"
        },
        "skip_three_ds": true,
        "success_return_url": "https://redirect.me/goodstuff",
        "failure_return_url": "https://redirect.me/badstuff",
        "billing_information": {
            "first_name": "John",
            "last_name": "Doe",
            "email": "john@xendit.co",
            "country": "DE",
            "street_line1": "jalan raya",
            "street_line2": "kampung",
            "city": "jakarta",
            "province_state": "jakarta",
            "postal_code": "12345",
            "phone_number": "+661234567890"
        }
    }
}'
```

Response

```
{
    "payment_token_id": "pt-d366d376-8b53-85d1-b1f6-1a40fb6be227",
    "status": "ACTIVE",
    "channel_code": "CARDS",
    "business_id": "5fc74109afec33733f06cef2",
    "country": "ID",
    "reference_id": "session-test-response-pt-1795157907",
    "currency": "IDR",
    "created": "2026-11-20T06:58:27.158Z",
    "updated": "2026-11-20T06:58:27.158Z",
    "channel_properties": {
        "card_details": {
            "masked_card_number": "400000XXXXXX1091",
            "expiry_month": "04",
            "expiry_year": "2030",
            "fingerprint": "63b25c13189b86001918cfed",
            "type": "CREDIT",
            "network": "VISA",
            "country": "ID",
            "issuer": "BRI",
            "cardholder_first_name": "John",
            "cardholder_last_name": "Suminto",
            "cardholder_email": "john.snow@gmail.com",
            "cardholder_phone_number": "+6285210135600"
        },
        "success_return_url": "https://redirect.me/goodstuff",
        "failure_return_url": "https://redirect.me/badstuff",
        "skip_three_ds": true,
        "card_on_file_type": "CUSTOMER_UNSCHEDULED",
        "transaction_sequence": "INITIAL",
        "billing_information": {
            "first_name": "John",
            "last_name": "Doe",
            "email": "john@xendit.co",
            "country": "DE",
            "street_line1": "jalan raya",
            "street_line2": "kampung",
            "city": "jakarta",
            "province_state": "jakarta",
            "postal_code": "12345",
            "phone_number": "+661234567890"
        }
    },
    "actions": [],
    "token_details": {
        "authorization_data": {
            "network_response_code": "00",
            "network_response_code_descriptor": "Approved and completed sucessfully",
            "cvn_verification_result": "MATCH",
            "address_verification_result": "MATCH",
            "authorization_code": "191534",
            "retrieval_reference_number": "632306270802",
            "acquirer_merchant_id": "xendit_ctv_agg",
            "reconciliation_id": "7951579074436824603813",
            "network_transaction_id": "016153570198200"
        }
    }
}
```

**Master Account, on behalf of its Sub Account, uses the Master Account’s Token**

using for-user-id of sub-account: 6a2a7790a6013d07a72867b5

```
curl --location 'https://api.xendit.co/v3/payment_requests' \
--header 'api-version: 2024-11-11' \
--header 'for-user-id: 6a2a7790a6013d07a72867b5' \
--data-raw '
{
    "payment_token_id": "pt-d366d376-8b53-85d1-b1f6-1a40fb6be227", // M
    "type": "PAY",
    "country": "ID",
    "currency": "IDR",
    "request_amount": 10000,
    "capture_method": "AUTOMATIC",
    "reference_id": "test_reference_id_1795600569",
    "description": "test_description_1795600569",
    "channel_properties": {
        "card_details": {
            "cvn": "123"
        },
        "skip_three_ds": true
    },
    "metadata": {
        "foo": "bar"
    }
}
```

Response

```
{
    "payment_request_id": "pr-0ef6dc27-8aae-858c-bd48-fc9b9a0fe515",
    "status": "SUCCEEDED",
    "type": "PAY",
    "channel_code": "CARDS",
    "business_id": "6a2a7790a6013d07a72867b5",
    "country": "ID",
    "reference_id": "test_reference_id_1795600567",
    "currency": "IDR",
    "capture_method": "AUTOMATIC",
    "request_amount": 10000,
    "created": "2026-11-25T09:56:08.903Z",
    "updated": "2026-11-25T09:56:08.920Z",
    "channel_properties": {
        "skip_three_ds": true,
        "card_on_file_type": "CUSTOMER_UNSCHEDULED",
        "transaction_sequence": "SUBSEQUENT",
        "billing_information": {
            "first_name": "John",
            "last_name": "Doe",
            "email": "john@xendit.co",
            "country": "DE",
            "street_line1": "jalan raya",
            "street_line2": "kampung",
            "city": "jakarta",
            "province_state": "jakarta",
            "postal_code": "12345",
            "phone_number": "+661234567890"
        }
    },
    "description": "test_description_1795600567",
    "metadata": {
        "foo": "bar"
    },
    "payment_token_id": "pt-d366d376-8b53-85d1-b1f6-1a40fb6be227",
    "latest_payment_id": "py-0ef6dc27-8aae-858c-bd48-fc9b9a0fe515",
    "latest_payment": {
        "payment_id": "py-0ef6dc27-8aae-858c-bd48-fc9b9a0fe515",
        "business_id": "6a2a7790a6013d07a72867b5",
        "reference_id": "test_reference_id_1795600567",
        "payment_request_id": "pr-0ef6dc27-8aae-858c-bd48-fc9b9a0fe515",
        "payment_token_id": "pt-d366d376-8b53-85d1-b1f6-1a40fb6be227",
        "type": "PAY",
        "country": "ID",
        "currency": "IDR",
        "request_amount": 10000,
        "capture_method": "AUTOMATIC",
        "channel_code": "CARDS",
        "status": "SUCCEEDED",
        "created": "2026-11-25T09:56:08.903Z",
        "updated": "2026-11-25T09:56:08.920Z",
        "captures": [
            {
                "capture_id": "cptr-7da0a3f6-3a5a-85a8-8c2e-ea1ed9371ec1",
                "capture_timestamp": "2026-11-25T09:56:09.428Z",
                "capture_amount": 10000
            }
        ],
        "metadata": {
            "foo": "bar"
        },
        "payment_details": {
            "authorization_data": {
                "network_response_code": "00",
                "network_response_code_descriptor": "Approved and completed sucessfully",
                "address_verification_result": "NOT_AVAILABLE",
                "authorization_code": "695516",
                "retrieval_reference_number": "632909805071",
                "acquirer_merchant_id": "xendit_ctv_agg",
                "reconciliation_id": "7956005695766316503813",
                "network_transaction_id": "1204MPLUNMYG8"
            }
        }
    },
    "actions": []
}
```

## Eligibility

Token sharing is available only for accounts in a XenPlatform relationship, which means a master account and its sub-accounts.

It is not available for standalone accounts that are not part of a XenPlatform structure.

Token sharing applies to your platform as a whole. You can't limit it to selected sub-accounts. For example, you can't share a token with the master account and Sub-account B while excluding Sub-account C.

---

## Activate token sharing

Token sharing is not turned on by default. Xendit reviews each request before activating it.

1. Request activation. Contact Merchant Support at help@xendit.co, or your Account Manager or Customer Success Manager. Explain your use case and how you plan to use shared tokens across your platform.
2. Get your shopper's consent. Before a shopper a card, show them terms and conditions that clearly say their saved card can be used for transactions with other sub-merchants on your platform. You are responsible for collecting this consent.
3. Xendit reviews your use case. Xendit assesses your business use case and the shopper flow. As part of the review, Xendit also looks at how the accounts in your platform are set up.
4. Xendit activates token sharing. If your request is approved, Xendit turns on token sharing for your platform.
5. Create new tokens. After activation, create new tokens as you normally do. Those new tokens can be used across all accounts in your platform.

## Things to know

- **Only new tokens**. Create tokens after token sharing is active. Tokens created before activation are not covered.

## Related

- [Overview](/xenplatform-overview.md)
