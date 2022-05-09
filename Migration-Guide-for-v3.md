## Changes in this major version

* This release includes support for the new [Orders API](https://site-admin.stripe.com/docs/orders), which replaces the legacy Orders API. 
  * We deprecated the legacy Orders API in October 2019 as it does not work with [Strong Customer Authentication](https://stripe.com/docs/strong-customer-authentication).
  * If you are a user of the legacy Orders API, if you are logged into stripe.com, you will be able to view information about the legacy Orders API in the [documentation](https://stripe.com/docs/orders/guide) and [API Reference](https://stripe.com/docs/api/orders_legacy)
  * If you are a user of the legacy Orders API, we recommend you upgrade to the [new API](https://site-admin.stripe.com/docs/orders). However as of 2022-05-09, the new Orders API does not yet support Order returns.
  * The last version of `stripe-python` that supports the legacy Orders API is [v5.55.0](https://github.com/stripe/stripe-python/releases/tag/v2.76.0). If you are unable to upgrade to the new Orders API, you must remain on v2 of stripe-python to continue using the legacy Orders API.

* This release renames a method `financial_connections.account.refresh` to `financial_connections.account.refresh_account` to avoid conflicting with an internal library method. This method was released recently in [v5.55.0](https://github.com/stripe/stripe-python/releases/tag/v2.76.0) so although it is a breaking change, it is unlikely to affect many users.