The v12 of the Python SDK uses the API version `2025-03-31.basil`. If the format of this API version looks new to you, see our [new API release process](https://stripe.com/blog/introducing-stripes-new-api-release-process)

The new API version comes with a quite a few breaking changes, most notably:
* Billing changes: We removed or reorganized a number of capabilities, including legacy usage-based billing and a migration from the Upcoming Invoice API to the Create Preview API. Many of these breaking changes are preparing our APIs for future updates later this year in the Basil release.
* Total counts no longer supported on lists: You can [no longer expand](https://docs.stripe.com/changelog/basil/2025-03-31/deprecate-total-count-expansion) the total_count property on lists, because this is no longer a recommended integration pattern.
* Checkout Sessions for subscriptions [now postpone creation of subscriptions](https://docs.stripe.com/changelog/basil/2025-03-31/checkout-legacy-subscription-upgrade) until after the user completes payment—this both improves latency on all Checkout Session API calls and fixes a common bug where customers couldn’t modify billing details after the first payment attempt.

Please review our [API changelog for 2025-03-31.basil](https://docs.stripe.com/changelog/basil#2025-03-31.basil) to understand all the breaking changes to the Stripe API, the reasons behind them and potential alternatives.

The [Python SDK specific changelog for v12](https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1200---2025-04-01) will have the corresponding changes in the SDKs as well as SDK specific breaking changes.