---
title: "Configure the checkout experience"
description: "Learn how to optimize the checkout experience for shoppers using checkout settings such as dynamic payment method ordering."
url: "https://docs.adyen.com/online-payments/checkout-settings"
source_url: "https://docs.adyen.com/online-payments/checkout-settings.md"
canonical: "https://docs.adyen.com/online-payments/checkout-settings"
last_modified: "2019-09-06T14:25:00+02:00"
language: "en"
---

# Configure the checkout experience

Learn how to optimize the checkout experience for shoppers using checkout settings such as dynamic payment method ordering.

[View source](/online-payments/checkout-settings.md)

Checkout settings let you personalize the checkout experience for shoppers. For example, manage which payment methods you present to shoppers in certain countries or regions, and in what order. Or, use dynamic payment method ordering to optimize for conversion or cost.

## Requirements

Before you begin, take into account the following requirements and limitations.

| Requirement                                    | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Integration type**                           | Make sure that you have built an online payments integration that uses the Checkout API. Recommended integration to benefit from Adyen Uplift and other features without additional configuration:- Web Drop-in v6 or later: [Sessions flow](/online-payments/build-your-integration/sessions-flow?platform=Web\&integration=Drop-in)                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **[Customer Area roles](/account/user-roles)** | You need one of the following roles:- **Merchant admin**
- **Change payment methods**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Limitations**                                | Dynamic payment method ordering can only be applied if your integration meets the Personalize module [requirements](/uplift/uplift-requirements#module-requirements). Dynamic payment method ordering does not work when you [manually order payment methods](#checkout-payment-method). The impact of dynamic ordering is limited when you use [allowedPaymentMethods](https://docs.adyen.com/api-explorer/Checkout/latest/post/paymentMethods#request-allowedPaymentMethods) or [blockedPaymentMethods](https://docs.adyen.com/api-explorer/Checkout/latest/post/paymentMethods#request-blockedPaymentMethods) to [customize rendered payment methods for specific transactions](/online-payments/build-your-integration/sessions-flow/?platform=Web\&integration=Drop-in#custom-order-of-payment-methods). |
| **Setup steps**                                | Dynamic payment method ordering is supported without additional configuration for Web Drop-in v6 or later using the Sessions flow. Other integration types require additional configuration, see [link a shopper to a checkout session](#checkout-shopper-conversion-id).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

## Checkout settings

For each merchant account, you can configure different checkout settings in your Customer Area that help you personalize the checkout experience for shoppers.

To configure settings, in your [Customer Area](https://ca-live.adyen.com/):

1. Switch to the merchant account.
2. Go to **Payments** > **Checkout settings**.

The following settings let you configure payment method settings for your checkout, for example how to order payment methods:

* [Payment methods](#checkout-payment-method)
* [Dynamic ordering](#checkout-payment-method-ordering)

You can use the [checkout dashboard](#checkout-dashboard) to monitor dynamic payment ordering and gain actionable insights to help you identify, quantify, and prioritize changes to your checkout experience.

## Payment methods

You can manually add, remove, or order payment methods per country or region.

1. On the **Checkout settings** page, select **Payment methods**.
2. Select the country that you want to configure and make the changes for that country or region.

You can repeat these steps to configure settings for more countries. To do so, select a different country and configure the payment method settings for that country. The settings apply when a shopper initiates a checkout session with a shopper country code that corresponds with the payment method configuration for that country.

Optionally, you can [run an experiment](/uplift/uplift-experiments) to analyze the impact on conversion and cost of temporarily removing a payment method from your checkout page in a country or region.

When you enable [dynamic payment method ordering](#checkout-payment-method-ordering), the configurations set in payment methods no longer apply.

## Dynamic ordering

You can configure checkout to dynamically order payment methods in the checkout form based on your preferred optimization strategy: cost or conversion.

When enabled, checkout dynamically changes the payment method order based on machine learning insights gathered from current and historical transaction details. The order is optimized based on data such as shopper preferences derived from previous transactions, location, device, and currency. You can monitor the effect in the [Checkout dashboard](#checkout-dashboard), or [run an experiment](/uplift/uplift-experiments/).

Dynamic payment method ordering is supported without additional configuration for Web Drop-in integrations using the Sessions flow. This integration includes the [shopperConversionId](https://docs.adyen.com/api-explorer/Checkout/latest/post/payments#request-shopperConversionId) field by default. Other integration types require that you include this field in your API requests to [link a shopper to a checkout session](#checkout-shopper-conversion-id).

### Enable dynamic payment method ordering

To enable dynamic ordering:

1. On the **Checkout settings** page, select **Dynamic ordering**.
2. Select **Activate**.
3. Select your goal, choose **Prioritize cost** or **Prioritize conversion**.
4. Select all or select specific countries or regions for which you want to apply this goal.
5. Select **Activate now**.

## Link a shopper to a checkout session

A checkout session for a shopper starts when you display the available payment methods on your checkout page. The session completes when they pay with their preferred payment method.

You have to track and connect a shopper from the start of the checkout flow until they make a payment. This is needed to track conversion rates, and track if the shopper who initiated the checkout flow actually continued to make a payment. You can monitor the effect in the [Checkout dashboard](#checkout-dashboard).

To connect the shopper to a single checkout session, we use the unique shopper conversion ID that you provide in the `shopperConversionId` field. This is done automatically for Web Drop-in v6 and later integrations using the Sessions flow.

When you use the Advanced flow, additional configuration is required, and you have to generate the ID and include it in the [shopperConversionId](https://docs.adyen.com/api-explorer/Checkout/latest/post/payments#request-shopperConversionId) field. Before you get the available payment methods with [/paymentMethods](https://docs.adyen.com/api-explorer/Checkout/latest/post/paymentMethods), you generate a unique shopper conversion ID on your front- or backend. Then, you include the same ID in the subsequent [/payments](https://docs.adyen.com/api-explorer/Checkout/latest/post/payments) request. Make sure that you use a unique ID for each checkout session, and that you do not regenerate the ID until the checkout is completed.

When you use the Sessions flow:

* We recommend that you provide shopper data when you create the session. At minimum, provide `shopperEmail`.
* The `shopperConversionId` is generated and included automatically.

When you use the Advanced flow:

* We recommend that you provide shopper data. At minimum, provide `shopperEmail`.
* Generate a unique `shopperConversionId` and include it in the [/paymentMethods](https://docs.adyen.com/api-explorer/Checkout/latest/post/paymentMethods) and [/payments](https://docs.adyen.com/api-explorer/Checkout/latest/post/payments) request.

## Tokenization

This setting will be removed from the checkout settings.

This setting only applies when you create payment links through the Customer Area. Use the [Pay by Link settings](/unified-commerce/pay-by-link/settings) instead.

## Checkout dashboard

The checkout dashboard lets you gain actionable insights to help you identify, quantify, and prioritize changes to your checkout experience. For example, you can review and filter data on the completion rate, how many validation errors occurred, and how long it took to complete a transaction. Based on your analysis you can make informed decisions on potential improvements.

To view the checkout dashboard in your [Customer Area](https://ca-live.adyen.com/):

1. Go to **Analytics** > **Checkout analytics**.

2. Review the information in the dashboard tabs to gather insights:

   * **Overview**
   * **Shopper insights**
   * **Dynamic ordering**
   * **Completion rate**
   * **Validation errors**

## See also

* [Adyen Uplift landing page](/uplift)
* [Adyen Uplift detailed requirements and recommendations](/uplift/uplift-requirements/)
* [Adyen Uplift experiments](/uplift/uplift-experiments/)
