# Changelog

## 1.5.0
> Released on 2026/12/22

### Features
* Upgrade to Kong Gateway v3.17
  * Add support for new plugins `kong-gateway_plugin_analytics_dimensions`, `kong-gateway_plugin_hmac_signature_validator` and `kong-gateway_plugin_kong_circuit_breaker`

### Chores
* Bumping dependencies, including Go 1.27.5
* Bump Speakeasy to 1.814.3

## 1.4.1
> Released on 2026/10/27

### Breaking Changes
* None

### Chores
* Bumping dependencies, including Go 1.26.10
* Bump Speakeasy to 1.803.2

## 1.4.0
> Released on 2026/09/28

### Features
* Upgrade to Kong Gateway v3.16
  * Add support for new plugin `kong-gateway_plugin_entitlement_enforcement`
  * Add support for Dynamic plugin configuration to `kong-gateway_plugin_rate_limiting` and `kong-gateway_plugin_rate_limiting_advanced`, allowing users to provide expression-based configuration

## 1.3.0
> Released on 2026/09/07

### Features
* Upgrade to Kong Gateway v3.15.0.5 which includes support for cost-accounting fields (`cache_read_cost`, `cache_write_cost`, `cache_write_cost_list`, `context_window_factor`, `service_tier_factor`) in `kong-gateway_plugin_ai_proxy_advanced`, `kkong-gateway_plugin_ai_response_transformer` and `kong-gateway_plugin_ai_llm_as_judge` resources.

## 1.2.1
> Released on 2026/08/12

### Chores
* Bumping dependencies

## 1.2.0
> Released on 2026/07/06

### Features
* Upgrade to Kong Gateway 3.15
  * Add `kong-gateway_custom_plugin_streaming` and `kong-gateway_cloned_plugin` resources

## 1.1.0
> Released on 2026/04/24

### Features

* Upgrade to Kong Gateway 3.14
  * Add `plugin_ai_a2a_proxy`, `plugin_ai_custom_guardrail`, `plugin_ai_lakera_guard` and `plugin_metering_and_billing` resources
* Add support for RBAC resources: `rbac_role`, `rbac_role_entity`, `rbac_role_endpoint`, `rbac_user`, `rbac_user_role`, `group`, `group_role`

## 1.0.1
> Released on 2025/11/07

### Bug fixes

* Fix `gateway_plugin_datakit` nodes schema

## 1.0.0
> Released on 2025/10/20

The provider is now GA 🎉

## 0.6.0
> Released on 2025/10/08

### BREAKING CHANGES

* The provider now requires Kong Enterprise due to the addition of `workspace` support
* Resources no longer accept `consumer.id` as a property in addition to `consumer_id`
* `gateway_consumer_group_member` has been renamed to `consumer_group_member`
* `oidc_jwks` support has been removed (open an issue if you have a valid use case)

### Features

* All resources now support workspaces (with a default value `default`)
* You can now pass arbitrary `http_headers` to the provider setup block
* The `custom_plugin` resource has been added

## 0.5.2
> Released on 2025/07/14

### Bug Fixes

* The provider now works with terraform v1.12

## 0.5.1
> Released on 2025/06/09

### Bug Fixes

* Fixed a bug in the `file_log` plugin `path` validation that disallowed `/dev/stdout` as a path

## 0.5.0
> Released on 2025/05/01

### BREAKING CHANGES

* The properties `limit` and `window_size` now accept array of values in `ai-rate-limiting-advanced` plugin according to the Gateway 3.10 schema

### Features

* Add support for new Gateway 3.10 plugins:
  * `gateway_plugin_ai_rag_injector`
  * `gateway_plugin_ai_sanitizer`
  * `gateway_plugin_confluent_consume`
  * `gateway_plugin_kafka_consume`
  * `gateway_plugin_request_callout`

### Bug Fixes

* The `partials` field on Plugins is no longer sent by default, enabling support for versions of Gateway < 3.10

## 0.4.0
> Released on 2025/04/11

### BREAKING CHANGES

* Credentials (e.g. `basic_auth`, `key_auth`) now require a `consumer_id` to be provided

### Features
* Add support for `route_expression` `oidc_jwk`, `partial` and `target` resouces
* Add support for the following plugins
  * AI Azure Content Safety
  * AI Proxy Advanced
  * AI Rate Limiting Advanced
  * AI Semantic Cache
  * AI Semantic Prompt Guard
  * Confluent
  * Datadog Tracing
  * Header Cert Auth
  * Injection Protection
  * JSON Threat Protection
  * Redirect
  * Service Protection
  * Standard Webhooks
  * Upstream OAuth


## 0.3.0
> Released on 2024/11/26

### Features
* Add support for `admin_token` in the provider configuration to access secured admin APIs

## 0.2.1
> Released on 2024/09/16

### Bug Fixes
* Publish resource documentation on Terraform registry

## 0.2.0
> Released on 2024/06/11

### Features
* Add support for all plugins

## 0.1.0
> Released on 2024/06/18

* Initial release
