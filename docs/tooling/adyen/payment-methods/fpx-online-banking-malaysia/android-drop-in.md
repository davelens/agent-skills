---
title: "FPX Online Banking Malaysia Android Drop-in"
description: "Add FPX Online Banking Malaysia to your Drop-in integration."
url: "https://docs.adyen.com/payment-methods/fpx-online-banking-malaysia/android-drop-in"
source_url: "https://docs.adyen.com/payment-methods/fpx-online-banking-malaysia/android-drop-in.md"
canonical: "https://docs.adyen.com/payment-methods/fpx-online-banking-malaysia/android-drop-in"
last_modified: "2026-08-07T16:55:26+02:00"
language: "en"
---

# FPX Online Banking Malaysia Android Drop-in

Add FPX Online Banking Malaysia to your Drop-in integration.

[View source](/payment-methods/fpx-online-banking-malaysia/android-drop-in.md)

You can add FPX Online Banking Malaysia to your existing integration. The following instructions show only what you must add to your integration specifically for FPX Online Banking Malaysia.

If an instruction on this page corresponds with a step in the main integration guide, it includes a link to corresponding step of the main integration guide.

The additions you must make depends on the [server-side flow](/online-payments/build-your-integration) that your integration uses:

## Sessions flow Drop-in

### Drop-In-Before-You-Begin

## Requirements

| Requirement          | Description                                                                                                                                                                                                                                                      |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Integration type** | Make sure that you have an existing Sessions flow [Drop-in integration](/online-payments/build-your-integration/sessions-flow?platform=Android). Required version of [Checkout API](https://docs.adyen.com/api-explorer/Checkout/latest/overview): v68 or later. |
| **Setup steps**      | Before you begin, [add FPX Online Banking Malaysia in your Customer Area](/payment-methods/add-payment-methods).                                                                                                                                                 |

### Drop-In-Add-Parameters-Sessions-Request

## Add additional parameters to your /sessions request

You do not need to add any parameters when you [create a payment session](/online-payments/build-your-integration/sessions-flow?platform=Android\&integration=Drop-in#create-a-payment-session).

### Drop-In-Add-Configuration

## Add additional configuration for FPX Online Banking Malaysia

[Add a configuration object](/online-payments/build-your-integration/sessions-flow?platform=Android\&integration=Drop-in#3-optional-add-a-configuration-object) with the following parameters:

| Parameter              | Required | Description                                                          |
| ---------------------- | -------- | -------------------------------------------------------------------- |
| setSubmitButtonVisible |          | Set to **false** to hide the submit button. The default is **true**. |

**Add a configuration object**

```kotlin
val checkoutConfiguration = CheckoutConfiguration(
    ...
) {
     {
        setSubmitButtonVisible(value)
    }
}
```

### Drop-In-Test-And-Go-Live

## Test and go live

Using any issuer ID that is available for the Online banking Malaysia Component for the respective country/region, make Online banking Malaysia online banking test payments to test the different payment results.

Check the status of the Online banking Malaysia test payments in your [Customer Area](https://ca-test.adyen.com/) > **Payments** > **Payment list**.

Before you can accept live Online banking Malaysia payments, you need to [submit a request for Online banking Malaysia](/payment-methods/add-payment-methods) in your [live Customer Area](https://ca-live.adyen.com/).

## Advanced flow Drop-in

## Requirements

| Requirement           | Description                                                                                                                                                                                                                |   |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | - |
| **Integration type**  | Make sure that you have an existing Advanced flow [Android Drop-in integration](/online-payments/build-your-integration/advanced-flow?platform=Android).                                                                   |   |
| **Redirect handling** | Make sure that your existing integration is set up to [handle the redirect](/online-payments/build-your-integration/advanced-flow/?platform=Android\&integration=Drop-in#handle-the-redirect). `action.type`: **redirect** |   |
| **Setup steps**       | Before you begin, [add FPX Online Banking Malaysia in your Customer Area](/payment-methods/add-payment-methods).                                                                                                           |   |

### Add Additional Configuration

## Add additional configuration for FPX Online Banking Malaysia

[Add a configuration object](/online-payments/build-your-integration/advanced-flow/?platform=Android\&integration=Drop-in#3-optional-add-a-configuration-object) with the following parameters:

| Parameter              | Required | Description                                                          |
| ---------------------- | -------- | -------------------------------------------------------------------- |
| setSubmitButtonVisible |          | Set to **false** to hide the submit button. The default is **true**. |

**Add a configuration object**

```kotlin
val checkoutConfiguration = CheckoutConfiguration(
    ...
) {
     {
        setSubmitButtonVisible(value)
    }
}
```

### Add Additional Parameters Payments

## Add additional parameters to your /payments request

You do not need to add any parameters to the [/payments](https://docs.adyen.com/api-explorer/Checkout/latest/post/payments) request.

## Test and go live

Using any issuer ID that is available for the Online banking Malaysia Component for the respective country/region, make Online banking Malaysia online banking test payments to test the different payment results.

Check the status of the Online banking Malaysia test payments in your [Customer Area](https://ca-test.adyen.com/) > **Payments** > **Payment list**.

Before you can accept live Online banking Malaysia payments, you need to [submit a request for Online banking Malaysia](/payment-methods/add-payment-methods) in your [live Customer Area](https://ca-live.adyen.com/).
