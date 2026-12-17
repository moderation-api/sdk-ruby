# Changelog

## 3.9.0 (2026-12-17)

Full Changelog: [v3.8.0...v3.9.0](https://github.com/moderation-api/sdk-ruby/compare/v3.8.0...v3.9.0)

### API changes

- `GET /webhooks`: added the new `CONTENT_ALLOWED` enum value to the `data/items/eventTypes/items` response property for the response status `200`
- `GET /webhooks`: added the new `CONTENT_REJECTED` enum value to the `data/items/eventTypes/items` response property for the response status `200`
- `POST /webhooks`: added the new `CONTENT_ALLOWED` enum value to the `eventTypes/items` response property for the response status `200`
- `POST /webhooks`: added the new `CONTENT_REJECTED` enum value to the `eventTypes/items` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CONTENT_ALLOWED` enum value to the `eventTypes/items` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CONTENT_REJECTED` enum value to the `eventTypes/items` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CONTENT_ALLOWED` enum value to the `eventTypes/items` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CONTENT_REJECTED` enum value to the `eventTypes/items` response property for the response status `200`
- webhook `content.allowed` added
- webhook `content.rejected` added
- `POST /webhooks`: added the new `CONTENT_ALLOWED` enum value to the request property `eventTypes/items`
- `POST /webhooks`: added the new `CONTENT_REJECTED` enum value to the request property `eventTypes/items`
- `PUT /webhooks/{id}`: added the new `CONTENT_ALLOWED` enum value to the request property `eventTypes/items`
- `PUT /webhooks/{id}`: added the new `CONTENT_REJECTED` enum value to the request property `eventTypes/items`

## 3.8.0 (2026-12-14)

Full Changelog: [v3.7.0...v3.8.0](https://github.com/moderation-api/sdk-ruby/compare/v3.7.0...v3.8.0)

### API changes

- webhook `queue_item.new` added
- `POST webhook:author.action`: added the new required request property `data/object/moderator`
- `POST webhook:author.blocked`: added the new required request property `data/object/moderator`
- `POST webhook:author.suspended`: added the new required request property `data/object/moderator`
- `POST webhook:author.unblocked`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.action`: added the new required request property `data/object/item/severity`
- `POST webhook:queue_item.action`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.allowed`: added the new required request property `data/object/item/severity`
- `POST webhook:queue_item.allowed`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.rejected`: added the new required request property `data/object/item/severity`
- `POST webhook:queue_item.rejected`: added the new required request property `data/object/moderator`
- `POST webhook:queue_item.resolved`: added the new optional request property `data/object/moderator`
- `POST webhook:queue_item.resolved`: added the new required request property `data/object/item/severity`

## 3.7.0 (2026-12-02)

Full Changelog: [v3.6.0...v3.7.0](https://github.com/moderation-api/sdk-ruby/compare/v3.6.0...v3.7.0)

### ⚠ Breaking changes

- `POST webhook:campaign.new_brand_name`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign.new_website`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign.paused`: added the new required request property `data/object/useCases`
- `POST webhook:campaign.resumed`: added the new required request property `data/object/useCases`
- `POST webhook:campaign_cluster.allowed`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign_cluster.new`: added the new required request property `data/object/campaign/useCases`
- `POST webhook:campaign_cluster.rejected`: added the new required request property `data/object/campaign/useCases`

### API changes

- `POST webhook:campaign.new_brand_name`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign.new_website`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign.paused`: removed the request property `data/object/useCase`
- `POST webhook:campaign.resumed`: removed the request property `data/object/useCase`
- `POST webhook:campaign_cluster.allowed`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign_cluster.new`: removed the request property `data/object/campaign/useCase`
- `POST webhook:campaign_cluster.rejected`: removed the request property `data/object/campaign/useCase`
- a breaking change was detected but the version is still `1.1.0`
- `GET /brands`: endpoint added
- `POST /brands`: endpoint added
- `DELETE /brands/{id}`: endpoint added
- `GET /brands/{id}`: endpoint added
- `PUT /brands/{id}`: endpoint added
- `GET /campaigns`: endpoint added
- `POST /campaigns`: endpoint added
- `DELETE /campaigns/{id}`: endpoint added
- `GET /campaigns/{id}`: endpoint added
- `PUT /campaigns/{id}`: endpoint added

## 3.6.0 (2026-11-30)

Full Changelog: [v3.5.0...v3.6.0](https://github.com/moderation-api/sdk-ruby/compare/v3.5.0...v3.6.0)

### API changes

- `GET /webhooks`: added the new `BRAND_BLOCKED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `BRAND_ENABLED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_PAUSED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `GET /webhooks`: added the new `CAMPAIGN_RESUMED` enum value to the `data/items/eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `BRAND_BLOCKED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `BRAND_ENABLED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_PAUSED` enum value to the `eventTypes/items/` response property for the response status `200`
- `POST /webhooks`: added the new `CAMPAIGN_RESUMED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `BRAND_BLOCKED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `BRAND_ENABLED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_PAUSED` enum value to the `eventTypes/items/` response property for the response status `200`
- `GET /webhooks/{id}`: added the new `CAMPAIGN_RESUMED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `BRAND_BLOCKED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `BRAND_ENABLED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_PAUSED` enum value to the `eventTypes/items/` response property for the response status `200`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_RESUMED` enum value to the `eventTypes/items/` response property for the response status `200`
- a breaking change was detected but the version is still `1.1.0`
- webhook `brand.blocked` added
- webhook `brand.enabled` added
- webhook `campaign.new_brand_name` added
- webhook `campaign.new_website` added
- webhook `campaign.paused` added
- webhook `campaign.resumed` added
- webhook `campaign_cluster.allowed` added
- webhook `campaign_cluster.new` added
- webhook `campaign_cluster.rejected` added
- `POST /webhooks`: added the new `BRAND_BLOCKED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `BRAND_ENABLED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_PAUSED` enum value to the request property `eventTypes/items/`
- `POST /webhooks`: added the new `CAMPAIGN_RESUMED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `BRAND_BLOCKED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `BRAND_ENABLED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_ALLOWED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_NEW` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_CLUSTER_REJECTED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_BRAND_NAME` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_NEW_WEBSITE` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_PAUSED` enum value to the request property `eventTypes/items/`
- `PUT /webhooks/{id}`: added the new `CAMPAIGN_RESUMED` enum value to the request property `eventTypes/items/`

## 3.5.0 (2026-11-30)

Full Changelog: [v3.4.0...v3.5.0](https://github.com/moderation-api/sdk-ruby/compare/v3.4.0...v3.5.0)

### API changes

- `GET /actions`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /actions`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /actions`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /actions/execute`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/execute`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/execute`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /actions/execute`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /actions/{actionId}/execute`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /actions/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /actions/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /actions/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/authors`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/authors`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/authors`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/authors`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/authors`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/automation`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/automation`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/automation`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/automation`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/automation`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/channels`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/channels`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/channels`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/channels`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/channels`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/policies`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/policies`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/policies`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/policies`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/policies`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/summary`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/summary`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/summary`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/summary`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/summary`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/volumes`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/volumes`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /analytics/volumes`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /analytics/volumes`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /analytics/volumes`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /auth`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /auth`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /auth`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /auth`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /authors`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /authors`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /authors`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /authors`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /authors/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /authors/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /authors/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `DELETE /authors/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /authors/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /authors/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /authors/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `PUT /authors/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /authors/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/block`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/block`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/block`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /authors/{id}/block`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/suspend`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/suspend`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/suspend`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /authors/{id}/suspend`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/unblock`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/unblock`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors/{id}/unblock`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /authors/{id}/unblock`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `DELETE /channels/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /channels/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /channels/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `PUT /channels/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /channels/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /channels/{id}/duplicate`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /channels/{id}/duplicate`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/allow`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/allow`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/allow`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /content/{id}/allow`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/reject`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/reject`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /content/{id}/reject`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /content/{id}/reject`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /feedback`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /moderate`: added the new `brand_block` enum value to the `recommendation/reason_codes/items/anyOf[subschema #1]/` response property for the response status `200`
- `POST /moderate`: added the new `campaign_drift` enum value to the `recommendation/reason_codes/items/anyOf[subschema #1]/` response property for the response status `200`
- `POST /moderate`: added the new `campaign_paused` enum value to the `recommendation/reason_codes/items/anyOf[subschema #1]/` response property for the response status `200`
- `POST /moderate`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /moderate`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /moderate/image`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /moderate/image`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /moderate/text`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /moderate/text`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /projects`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /projects/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /projects/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /projects/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `DELETE /projects/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /projects/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `PUT /projects/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /projects/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/api-keys`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/api-keys`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/api-keys`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects/{id}/api-keys`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /projects/{id}/api-keys`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects/{id}/duplicate`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /projects/{id}/duplicate`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /projects/{projectId}/channels`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /projects/{projectId}/channels`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /projects/{projectId}/channels`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue/{id}/items`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/items`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /queue/{id}/items/resolve`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /queue/{id}/items/resolve`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /queue/{id}/items/{itemId}/resolve`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /queue/{id}/items/{itemId}/resolve`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /queue/{id}/items/{itemId}/unresolve`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `POST /queue/{id}/items/{itemId}/unresolve`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/stats`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/stats`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/stats`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /queue/{id}/stats`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/stats`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /webhooks`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /webhooks/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /webhooks/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /webhooks/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /webhooks/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /wordlist`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /wordlist`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /wordlist/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /wordlist/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `PUT /wordlist/{id}`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `campaigns_not_enabled` enum value to the `code` response property for the response status `403`
- `GET /wordlist/{id}/embedding-status`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}/embedding-status`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `DELETE /wordlist/{id}/words`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `brand_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `campaign_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `rule_key_taken` enum value to the `code` response property for the response status `400`
- `POST /wordlist/{id}/words`: added the new `rule_not_found` enum value to the `code` response property for the response status `404`
- a breaking change was detected but the version is still `1.1.0`
- `GET /channels/{id}`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `GET /channels/{id}`: added the required property `casebookRulePosition` to the response with the `200` status
- `GET /channels/{id}`: added the required property `ruleDefaultAction` to the response with the `200` status
- `GET /channels/{id}`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `GET /channels/{id}`: added the required property `severityThresholdBlock` to the response with the `200` status
- `GET /channels/{id}`: added the required property `severityThresholdReview` to the response with the `200` status
- `GET /channels/{id}`: added the required property `severityTriageEnabled` to the response with the `200` status
- `PUT /channels/{id}`: added the new optional request property `casebookRuleEnabled`
- `PUT /channels/{id}`: added the new optional request property `casebookRulePosition`
- `PUT /channels/{id}`: added the new optional request property `ruleDefaultAction`
- `PUT /channels/{id}`: added the new optional request property `ruleEvaluationMode`
- `PUT /channels/{id}`: added the new optional request property `severityThresholdBlock`
- `PUT /channels/{id}`: added the new optional request property `severityThresholdReview`
- `PUT /channels/{id}`: added the new optional request property `severityTriageEnabled`
- `PUT /channels/{id}`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `casebookRulePosition` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `ruleDefaultAction` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `severityThresholdBlock` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `severityThresholdReview` to the response with the `200` status
- `PUT /channels/{id}`: added the required property `severityTriageEnabled` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `casebookRulePosition` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `ruleDefaultAction` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `severityThresholdBlock` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `severityThresholdReview` to the response with the `200` status
- `POST /channels/{id}/duplicate`: added the required property `severityTriageEnabled` to the response with the `200` status
- `GET /channels/{id}/guidelines`: endpoint added
- `PATCH /channels/{id}/guidelines`: endpoint added
- `GET /channels/{id}/policies`: endpoint added
- `PATCH /channels/{id}/policies`: endpoint added
- `POST /channels/{id}/policies/{policyId}/upgrade`: endpoint added
- `GET /channels/{id}/rules`: endpoint added
- `POST /channels/{id}/rules`: endpoint added
- `GET /channels/{id}/rules/fields`: endpoint added
- `POST /channels/{id}/rules/simulate`: endpoint added
- `GET /channels/{id}/wordlists`: endpoint added
- `PATCH /channels/{id}/wordlists`: endpoint added
- `POST /moderate`: added the new optional request property `campaign`
- `POST /moderate`: added the optional property `campaign` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/casebookRuleEnabled` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/casebookRulePosition` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/ruleDefaultAction` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/ruleEvaluationMode` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/severityThresholdBlock` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/severityThresholdReview` to the response with the `200` status
- `GET /projects/{projectId}/channels`: added the required property `data/items/severityTriageEnabled` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `casebookRuleEnabled` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `casebookRulePosition` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `ruleDefaultAction` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `ruleEvaluationMode` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `severityThresholdBlock` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `severityThresholdReview` to the response with the `200` status
- `POST /projects/{projectId}/channels`: added the required property `severityTriageEnabled` to the response with the `200` status
- `GET /queue/{id}/items`: added the new enum value `ROBOCALL_DESC` to the `query` request parameter `sort`
- `DELETE /rules/{id}`: endpoint added
- `GET /rules/{id}`: endpoint added
- `PUT /rules/{id}`: endpoint added

## 3.4.0 (2026-10-29)

Full Changelog: [v3.3.0...v3.4.0](https://github.com/moderation-api/sdk-ruby/compare/v3.3.0...v3.4.0)

### API changes

- `POST /moderate`: added the new `hidden_lookalike` enum value to the request property `policies/items/oneOf[subschema #36: Unicode Spoofing]/signals/propertyNames/`
- `POST /moderate`: added the new `leetspeak` enum value to the request property `policies/items/oneOf[subschema #36: Unicode Spoofing]/signals/propertyNames/`
- `DELETE /wordlist/{id}`: endpoint added

## 3.3.0 (2026-10-28)

Full Changelog: [v3.2.0...v3.3.0](https://github.com/moderation-api/sdk-ruby/compare/v3.2.0...v3.3.0)

### API changes

- `POST /actions/execute`: added the new optional request property `createCasebookCase`
- `POST /actions/execute`: added the new optional request property `moderator`
- `POST /authors/{id}/block`: endpoint added
- `POST /authors/{id}/suspend`: endpoint added
- `POST /authors/{id}/unblock`: endpoint added
- `POST /content/{id}/allow`: endpoint added
- `POST /content/{id}/reject`: endpoint added

## 3.2.0 (2026-10-26)

Full Changelog: [v3.1.1...v3.2.0](https://github.com/moderation-api/sdk-ruby/compare/v3.1.1...v3.2.0)

### ⚠ Breaking changes

- `GET /authors`: removed the enum value `reportCount` from the `query` request parameter `sortBy`
- `GET /queue/{id}`: the response property `queue/description` became nullable for the status `200`
- `GET /queue/{id}`: removed the required property `queue/filter` from the response with the `200` status
- `GET /queue/{id}/items`: added `subschema #1, subschema #2` to the `data/items/content` response property `anyOf` list for the response status `200`
- `GET /queue/{id}/items`: the response property `data/items/authorId` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/contentType` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/conversationId` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/language` became nullable for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/labels/items/flagged` became optional for the status `200`
- `GET /queue/{id}/items`: the `data/items/content` response's property `type` changed from `string` to `any` for status `200`
- `POST /queue/{id}/items/{itemId}/resolve`: removed the request body
- `POST /queue/{id}/items/{itemId}/unresolve`: removed the request body
- `GET /queue/{id}/stats`: the response property `topReviewers/items/name` became nullable for the status `200`
- `GET /queue/{id}/stats`: the response property `topReviewers/items/userId` became nullable for the status `200`
- `GET /queue/{id}/stats`: removed the required property `actionStats` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `reviewStats/averageTimeToReview` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `topReviewers/items/averageTimePerReview` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `topReviewers/items/topActions` from the response with the `200` status
- `GET /queue/{id}/stats`: removed the required property `trends/flaggedContentTrends` from the response with the `200` status

### API changes

- `GET /actions`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /actions`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /actions/execute`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /actions/execute`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /actions/{actionId}/execute`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /actions/{actionId}/execute`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /actions/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /actions/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /actions/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /actions/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /actions/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /actions/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /auth`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /auth`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /auth`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /authors`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /authors`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /authors`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /authors/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /authors/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /authors/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /authors/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /authors/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /channels/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /channels/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /channels/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /channels/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /channels/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /channels/{id}/duplicate`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /channels/{id}/duplicate`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /moderate`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /moderate/image`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /moderate/text`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /projects`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /projects/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /projects/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /projects/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{id}/duplicate`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /projects/{id}/duplicate`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /projects/{projectId}/channels`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /projects/{projectId}/channels`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /projects/{projectId}/channels`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /queue/{id}/items`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/items`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /queue/{id}/items/{itemId}/resolve`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /queue/{id}/items/{itemId}/unresolve`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/stats`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /queue/{id}/stats`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /webhooks`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /webhooks/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /webhooks/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /webhooks/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /webhooks/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /wordlist`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `PUT /wordlist/{id}`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `PUT /wordlist/{id}`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /wordlist/{id}/embedding-status`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `GET /wordlist/{id}/embedding-status`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `DELETE /wordlist/{id}/words`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `DELETE /wordlist/{id}/words`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `POST /wordlist/{id}/words`: added the new `project_name_ambiguous` enum value to the `code` response property for the response status `400`
- `POST /wordlist/{id}/words`: added the new `queue_item_not_found` enum value to the `code` response property for the response status `404`
- `GET /authors`: deleted the `query` request parameter `contentTypes`
- `GET /queue/{id}/items`: deleted the `query` request parameter `sortDirection`
- `GET /queue/{id}/items`: deleted the `query` request parameter `sortField`
- a breaking change was detected but the version is still `1.1.0`
- `GET /analytics/authors`: endpoint added
- `GET /analytics/automation`: endpoint added
- `GET /analytics/channels`: endpoint added
- `GET /analytics/policies`: endpoint added
- `GET /analytics/summary`: endpoint added
- `GET /analytics/volumes`: endpoint added
- `POST /feedback`: endpoint added
- `POST /projects/{id}/api-keys`: endpoint added
- `GET /queue`: endpoint added
- `GET /queue/{id}`: the `queue/resolvedItemsCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}`: the `queue/totalItemsCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}`: the `queue/unresolvedItemsCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}`: added the required property `queue/isDefault` to the response with the `200` status
- `GET /queue/{id}/items`: added the new optional `query` request parameter `sort`
- `GET /queue/{id}/items`: added the optional property `data/items/labels/items/manual` to the response with the `200` status
- `GET /queue/{id}/items`: added the optional property `data/items/labels/items/matches` to the response with the `200` status
- `GET /queue/{id}/items`: added the optional property `data/items/labels/items/shadow_flagged` to the response with the `200` status
- `GET /queue/{id}/items`: removed the optional property `data/items/actions` from the response with the `200` status
- `GET /queue/{id}/items`: the response property `data/items/authorId` became required for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/contentType` became required for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/conversationId` became required for the status `200`
- `GET /queue/{id}/items`: the response property `data/items/language` became required for the status `200`
- `GET /queue/{id}/items`: added the required property `data/items/contentId` to the response with the `200` status
- `GET /queue/{id}/items`: added the required property `data/items/severity` to the response with the `200` status
- `POST /queue/{id}/items/resolve`: endpoint added
- `POST /queue/{id}/items/{itemId}/resolve`: removed the optional property `comment` from the response with the `200` status
- `POST /queue/{id}/items/{itemId}/unresolve`: the `status` response property for the response status `200` was restricted to a list of enum values
- `GET /queue/{id}/stats`: removed the optional property `topReviewers/items/accuracyScore` from the response with the `200` status
- `GET /queue/{id}/stats`: the `reviewStats/totalPending` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}/stats`: the `reviewStats/totalReviewed` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}/stats`: the `topReviewers/items/reviewCount` response's property `type` was narrowed from `number` to `integer` for status `200`
- `GET /queue/{id}/stats`: the `trends/dailyReviewCounts/items/count` response's property `type` was narrowed from `number` to `integer` for status `200`
- `POST /wordlist`: endpoint added

## 3.1.1 (2026-10-22)

Full Changelog: [v3.1.0...v3.1.1](https://github.com/moderation-api/sdk-ruby/compare/v3.1.0...v3.1.1)

### Chores

- Update the generated code.

## 3.1.0 (2026-10-22)

Full Changelog: [v3.0.0...v3.1.0](https://github.com/moderation-api/sdk-ruby/compare/v3.0.0...v3.1.0)

### API changes

- Update to the latest API spec.

## 3.0.0 (2026-10-22)

A new major version of the Ruby SDK. Read the breaking changes before you upgrade.

```bash
gem install moderation_api -v "~> 3.0"
```

### Ruby-specific changes

- The module is `ModerationApi` (was `ModerationAPI`). Create the client with `ModerationApi::ModerationApi.new(secret_key: ENV.fetch("MODAPI_SECRET_KEY"))`.
- Requests are typed objects, for example `Operations::SubmitContentRequest.new(content: Operations::TextRequest.new(text: "..."))`, and responses carry the result in `.object`. Sorbet type signatures are included.
- Verify webhooks with `require "moderation_api/webhook_signature"` and `ModerationApi::WebhookSignature.construct_event(payload, signature)`.
### What's new

- **Covers the whole API**, including the management API (`projects`, `channels`), wordlists and the review queue.
- **Automatic pagination.** List methods return an iterator that fetches the next page for you.
- **Clear errors.** One error class per HTTP status (`BadRequestError`, `NotFoundError`, `RateLimitError`, ...). Every error has a specific `code` (for example `invalid_api_key`, `quota_exceeded` or `author_not_found`), a `request_id` and a `doc_url`. See [Errors](https://docs.moderationapi.com/api-reference/errors).
- **Retries** with exponential backoff on `429` and `5xx`, and timeouts per client or per request.
- **Webhook verification** that reads the secret from `MODAPI_WEBHOOK_SECRET`.

### Breaking changes

The SDK is now generated from our OpenAPI spec with a new generator. Most calls keep their names, but check these:

- **List responses** are `{ data, pagination }` instead of a plain array or a resource-specific shape, and list methods take `page` and `pageSize`.
- **Errors** have a new body: `code` is the specific error code, not the HTTP category. The old `data` field is gone.
- **Renamed:** `account.list` is now `account.retrieve`, and `actions.execute.execute` is now `actions.execute`.
- **Removed:** `actions.execute.executeByID` (use `actions.execute` with `actionId` or `actionKey`), `auth.*`, and `content.stream` (see [Real-time voice](https://docs.moderationapi.com/content-moderation/real-time-voice)).
- **Organization keys** work only with `projects` and `channels`; project keys work with everything else. Use one client per key. See the README.

The license is unchanged: Apache-2.0.

## 2.41.0 (2026-09-14)

Full Changelog: [v2.40.0...v2.41.0](https://github.com/moderation-api/sdk-ruby/compare/v2.40.0...v2.41.0)

### Features

* **api:** api update ([0bd8a67](https://github.com/moderation-api/sdk-ruby/commit/0bd8a67acc01c28b5d95cf976b9a573e779ec249))
* **api:** api update ([99151aa](https://github.com/moderation-api/sdk-ruby/commit/99151aa7336b11514ce4c78f1dabd55418c45c3a))

## 2.40.0 (2026-08-28)

Full Changelog: [v2.39.0...v2.40.0](https://github.com/moderation-api/sdk-ruby/compare/v2.39.0...v2.40.0)

### Features

* **api:** api update ([dd5d609](https://github.com/moderation-api/sdk-ruby/commit/dd5d6092584810958cd582203aac4da6f4ae7c62))

## 2.39.0 (2026-08-27)

Full Changelog: [v2.38.0...v2.39.0](https://github.com/moderation-api/sdk-ruby/compare/v2.38.0...v2.39.0)

### Features

* **api:** api update ([9900a33](https://github.com/moderation-api/sdk-ruby/commit/9900a33c21a106b0ba430aa630d88f8cf7f2ccb1))

## 2.38.0 (2026-08-27)

Full Changelog: [v2.37.0...v2.38.0](https://github.com/moderation-api/sdk-ruby/compare/v2.37.0...v2.38.0)

### Features

* **api:** api update ([c7386a5](https://github.com/moderation-api/sdk-ruby/commit/c7386a538a5d2a60cc887dad91f88c650ed6172a))

## 2.37.0 (2026-08-26)

Full Changelog: [v2.36.0...v2.37.0](https://github.com/moderation-api/sdk-ruby/compare/v2.36.0...v2.37.0)

### Features

* **api:** api update ([6e947f0](https://github.com/moderation-api/sdk-ruby/commit/6e947f0b9f9d7520877bd8ad03a1e30ed8bd8c68))

## 2.36.0 (2026-08-24)

Full Changelog: [v2.35.0...v2.36.0](https://github.com/moderation-api/sdk-ruby/compare/v2.35.0...v2.36.0)

### Features

* **api:** api update ([7710268](https://github.com/moderation-api/sdk-ruby/commit/7710268d6a85d13d3b4cb3cef7cee8c442f473c7))

## 2.35.0 (2026-08-21)

Full Changelog: [v2.34.0...v2.35.0](https://github.com/moderation-api/sdk-ruby/compare/v2.34.0...v2.35.0)

### Features

* **api:** api update ([ce30b48](https://github.com/moderation-api/sdk-ruby/commit/ce30b48c33ec082b8143b3af082d07de83c44a3d))

## 2.34.0 (2026-08-20)

Full Changelog: [v2.33.0...v2.34.0](https://github.com/moderation-api/sdk-ruby/compare/v2.33.0...v2.34.0)

### Features

* **api:** webhooks and stream ([ff603e8](https://github.com/moderation-api/sdk-ruby/commit/ff603e825cf163e821282148124e784545618518))

## 2.33.0 (2026-08-14)

Full Changelog: [v2.32.0...v2.33.0](https://github.com/moderation-api/sdk-ruby/compare/v2.32.0...v2.33.0)

### Features

* **api:** api update ([38b0b7a](https://github.com/moderation-api/sdk-ruby/commit/38b0b7a322cb95cc0f1f3ab8caea1d6f35d0e4bc))

## 2.32.0 (2026-08-13)

Full Changelog: [v2.31.0...v2.32.0](https://github.com/moderation-api/sdk-ruby/compare/v2.31.0...v2.32.0)

### Features

* **api:** api update ([4e48342](https://github.com/moderation-api/sdk-ruby/commit/4e483424d93298db61b5f1a10e858519b218015b))

## 2.31.0 (2026-08-07)

Full Changelog: [v2.30.0...v2.31.0](https://github.com/moderation-api/sdk-ruby/compare/v2.30.0...v2.31.0)

### Features

* **api:** api update ([51b061a](https://github.com/moderation-api/sdk-ruby/commit/51b061a53e5b8bcad198fd86761eebc861034f7f))

## 2.30.0 (2026-08-04)

Full Changelog: [v2.29.0...v2.30.0](https://github.com/moderation-api/sdk-ruby/compare/v2.29.0...v2.30.0)

### Features

* **api:** api update ([2a572ac](https://github.com/moderation-api/sdk-ruby/commit/2a572ac911b6ed3e6d96b1d98da8d0c98032ff68))

## 2.29.0 (2026-07-23)

Full Changelog: [v2.28.0...v2.29.0](https://github.com/moderation-api/sdk-ruby/compare/v2.28.0...v2.29.0)

### Features

* **api:** api update ([822b69b](https://github.com/moderation-api/sdk-ruby/commit/822b69bbab907b63366685eb43b33d42a49ec09c))

## 2.28.0 (2026-07-23)

Full Changelog: [v2.27.0...v2.28.0](https://github.com/moderation-api/sdk-ruby/compare/v2.27.0...v2.28.0)

### Features

* **api:** api update ([5db8ada](https://github.com/moderation-api/sdk-ruby/commit/5db8adafdfa072702d7e67b29c7a0f02598703d0))

## 2.27.0 (2026-07-20)

Full Changelog: [v2.26.0...v2.27.0](https://github.com/moderation-api/sdk-ruby/compare/v2.26.0...v2.27.0)

### Features

* **api:** api update ([f890a47](https://github.com/moderation-api/sdk-ruby/commit/f890a47040aecbada8bcfc78426c5dffc6b58c5a))

## 2.26.0 (2026-07-20)

Full Changelog: [v2.25.0...v2.26.0](https://github.com/moderation-api/sdk-ruby/compare/v2.25.0...v2.26.0)

### Features

* **api:** api update ([a646112](https://github.com/moderation-api/sdk-ruby/commit/a646112a9e230e28c00ed0a346426ff3e25589df))

## 2.25.0 (2026-07-20)

Full Changelog: [v2.24.0...v2.25.0](https://github.com/moderation-api/sdk-ruby/compare/v2.24.0...v2.25.0)

### Features

* **api:** api update ([2d2e61c](https://github.com/moderation-api/sdk-ruby/commit/2d2e61c8efde20f1bba72733af9ab5e59a9e694f))

## 2.24.0 (2026-07-18)

Full Changelog: [v2.23.0...v2.24.0](https://github.com/moderation-api/sdk-ruby/compare/v2.23.0...v2.24.0)

### Features

* **stlc:** configurable CI runner and private-production-repo support in workflow templates ([f3ec520](https://github.com/moderation-api/sdk-ruby/commit/f3ec5200eb8f5e8fbbec4143f1e0eda1563677cb))


### Chores

* **internal:** bound formatter parallelism to CPU count ([3980040](https://github.com/moderation-api/sdk-ruby/commit/398004079843e4072b9d33c1ba61740a0cdc7e10))

## 2.23.0 (2026-06-18)

Full Changelog: [v2.22.1...v2.23.0](https://github.com/moderation-api/sdk-ruby/compare/v2.22.1...v2.23.0)

### Features

* **api:** api update ([2baea97](https://github.com/moderation-api/sdk-ruby/commit/2baea9759f8cb9675a8c281eec3d740d464aa1fe))

## 2.22.1 (2026-06-17)

Full Changelog: [v2.22.0...v2.22.1](https://github.com/moderation-api/sdk-ruby/compare/v2.22.0...v2.22.1)

### Bug Fixes

* **client:** send content-type header for requests with an omitted optional body ([57f5fbd](https://github.com/moderation-api/sdk-ruby/commit/57f5fbd2d7f24ca09f81519c2aaca5500423622b))

## 2.22.0 (2026-06-02)

Full Changelog: [v2.21.0...v2.22.0](https://github.com/moderation-api/sdk-ruby/compare/v2.21.0...v2.22.0)

### Features

* **api:** api update ([f04cbbf](https://github.com/moderation-api/sdk-ruby/commit/f04cbbf7be3373c6a08b3e0192e5ba45690e962f))

## 2.21.0 (2026-06-02)

Full Changelog: [v2.20.0...v2.21.0](https://github.com/moderation-api/sdk-ruby/compare/v2.20.0...v2.21.0)

### Features

* **api:** api update ([250e1b4](https://github.com/moderation-api/sdk-ruby/commit/250e1b4849fff5f9dfe39c267b4641c23fc46358))

## 2.20.0 (2026-06-01)

Full Changelog: [v2.19.0...v2.20.0](https://github.com/moderation-api/sdk-ruby/compare/v2.19.0...v2.20.0)

### Features

* **api:** api update ([8ec8a3d](https://github.com/moderation-api/sdk-ruby/commit/8ec8a3dcbca0c79346a06743395b61214f299bb4))

## 2.19.0 (2026-06-01)

Full Changelog: [v2.18.0...v2.19.0](https://github.com/moderation-api/sdk-ruby/compare/v2.18.0...v2.19.0)

### Features

* **api:** api update ([c97f9da](https://github.com/moderation-api/sdk-ruby/commit/c97f9da47da0c1ce96b1ef07836273e1ba398ac8))

## 2.18.0 (2026-05-19)

Full Changelog: [v2.17.1...v2.18.0](https://github.com/moderation-api/sdk-ruby/compare/v2.17.1...v2.18.0)

### Features

* **api:** api update ([0b267b1](https://github.com/moderation-api/sdk-ruby/commit/0b267b13d3574e2c3b9d88114502d81541f595c1))

## 2.17.1 (2026-05-14)

Full Changelog: [v2.17.0...v2.17.1](https://github.com/moderation-api/sdk-ruby/compare/v2.17.0...v2.17.1)

### Bug Fixes

* **client:** elide content type header on requests without body ([c1a43a0](https://github.com/moderation-api/sdk-ruby/commit/c1a43a0212bdaf1c7f81e2c56c961e49e4830e61))

## 2.17.0 (2026-05-08)

Full Changelog: [v2.16.0...v2.17.0](https://github.com/moderation-api/sdk-ruby/compare/v2.16.0...v2.17.0)

### Features

* **api:** api update ([5cc0a27](https://github.com/moderation-api/sdk-ruby/commit/5cc0a27adbffaaf0a4e0f601ca87b781df81d3dd))

## 2.16.0 (2026-05-08)

Full Changelog: [v2.15.0...v2.16.0](https://github.com/moderation-api/sdk-ruby/compare/v2.15.0...v2.16.0)

### Features

* **api:** api update ([b84cbe4](https://github.com/moderation-api/sdk-ruby/commit/b84cbe4d456abf5ede25c5754295f498daa8b3ac))
* **api:** manual updates ([0293cc9](https://github.com/moderation-api/sdk-ruby/commit/0293cc979a8cae07a2b6a8fc12c34d882ce0337a))

## 2.15.0 (2026-05-06)

Full Changelog: [v2.14.0...v2.15.0](https://github.com/moderation-api/sdk-ruby/compare/v2.14.0...v2.15.0)

### Features

* **api:** api update ([db53bf6](https://github.com/moderation-api/sdk-ruby/commit/db53bf6ff1ba85a2a7fab66b097317133a377e5f))

## 2.14.0 (2026-04-29)

Full Changelog: [v2.13.0...v2.14.0](https://github.com/moderation-api/sdk-ruby/compare/v2.13.0...v2.14.0)

### Features

* **api:** api update ([ac53fee](https://github.com/moderation-api/sdk-ruby/commit/ac53feeb7fe66fde8f0eac2462e36f5c8aa5da6a))

## 2.13.0 (2026-04-28)

Full Changelog: [v2.12.0...v2.13.0](https://github.com/moderation-api/sdk-ruby/compare/v2.12.0...v2.13.0)

### Features

* support setting headers via env ([2988175](https://github.com/moderation-api/sdk-ruby/commit/298817593f2f217bd57565a76b38345097799ebf))

## 2.12.0 (2026-04-24)

Full Changelog: [v2.11.3...v2.12.0](https://github.com/moderation-api/sdk-ruby/compare/v2.11.3...v2.12.0)

### Features

* **api:** api update ([18b3b6d](https://github.com/moderation-api/sdk-ruby/commit/18b3b6dce2befe3c2b0051d0dc33b737d99308a9))


### Chores

* **internal:** more robust bootstrap script ([2217d9c](https://github.com/moderation-api/sdk-ruby/commit/2217d9c080e5fbc4276ec3fed81e91b51f9d653e))

## 2.11.3 (2026-04-09)

Full Changelog: [v2.11.2...v2.11.3](https://github.com/moderation-api/sdk-ruby/compare/v2.11.2...v2.11.3)

### Bug Fixes

* multipart encoding for file arrays ([7480479](https://github.com/moderation-api/sdk-ruby/commit/748047916ff78fc154b75fb4415fe6b06856bfde))

## 2.11.2 (2026-04-01)

Full Changelog: [v2.11.1...v2.11.2](https://github.com/moderation-api/sdk-ruby/compare/v2.11.1...v2.11.2)

### Bug Fixes

* align path encoding with RFC 3986 section 3.3 ([8562b22](https://github.com/moderation-api/sdk-ruby/commit/8562b22361b7f7c6db74a58f8d78f25e435bed3d))

## 2.11.1 (2026-04-01)

Full Changelog: [v2.11.0...v2.11.1](https://github.com/moderation-api/sdk-ruby/compare/v2.11.0...v2.11.1)

### Bug Fixes

* variable name typo ([65896b4](https://github.com/moderation-api/sdk-ruby/commit/65896b432a1ca9a1c720ec4fea8764081b7b9cae))

## 2.11.0 (2026-03-31)

Full Changelog: [v2.10.1...v2.11.0](https://github.com/moderation-api/sdk-ruby/compare/v2.10.1...v2.11.0)

### Features

* **api:** api update ([7003628](https://github.com/moderation-api/sdk-ruby/commit/70036284e49ac86dd1de5f1e9b10f908c35571cc))


### Chores

* **ci:** support opting out of skipping builds on metadata-only commits ([8cbba6f](https://github.com/moderation-api/sdk-ruby/commit/8cbba6fe84670b175bb6283c543ecff4bad13006))

## 2.10.1 (2026-03-27)

Full Changelog: [v2.10.0...v2.10.1](https://github.com/moderation-api/sdk-ruby/compare/v2.10.0...v2.10.1)

### Bug Fixes

* **internal:** correct multipart form field name encoding ([f710332](https://github.com/moderation-api/sdk-ruby/commit/f710332a0f8927edd71caa91c855a1cca2710a8d))


### Chores

* **ci:** skip lint on metadata-only changes ([083b65b](https://github.com/moderation-api/sdk-ruby/commit/083b65b9c992229d3fe0b881c79e0fc73b0a36ec))
* **internal:** tweak CI branches ([0861769](https://github.com/moderation-api/sdk-ruby/commit/0861769d4f2bb8c7ba7834f93c32bbd860a15f86))
* **internal:** update gitignore ([af42c22](https://github.com/moderation-api/sdk-ruby/commit/af42c22c331deba0b668e4c79835aeeec6107555))

## 2.10.0 (2026-03-16)

Full Changelog: [v2.9.0...v2.10.0](https://github.com/moderation-api/sdk-ruby/compare/v2.9.0...v2.10.0)

### Features

* **api:** api update ([d94c8d8](https://github.com/moderation-api/sdk-ruby/commit/d94c8d849f906261048e483206e4688307e04a27))


### Chores

* **ci:** add build step ([5c55bf8](https://github.com/moderation-api/sdk-ruby/commit/5c55bf8514f2c832772d10e7b55ba72eae983de2))
* **ci:** skip uploading artifacts on stainless-internal branches ([3228178](https://github.com/moderation-api/sdk-ruby/commit/3228178bf38e7382080b702b25be5b9007b522ea))
* **internal:** codegen related update ([1ba0c9c](https://github.com/moderation-api/sdk-ruby/commit/1ba0c9c906772f0ea6e7e06d88ceaf30f0677f84))
* **internal:** codegen related update ([9f1e242](https://github.com/moderation-api/sdk-ruby/commit/9f1e24274f62d4fb313ca30e267a5496c97a9339))

## 2.9.0 (2026-03-03)

Full Changelog: [v2.8.1...v2.9.0](https://github.com/moderation-api/sdk-ruby/compare/v2.8.1...v2.9.0)

### Features

* **api:** api update ([b6bc2c8](https://github.com/moderation-api/sdk-ruby/commit/b6bc2c86c329084595d528ead7516b002006cd7a))

## 2.8.1 (2026-02-27)

Full Changelog: [v2.8.0...v2.8.1](https://github.com/moderation-api/sdk-ruby/compare/v2.8.0...v2.8.1)

### Bug Fixes

* properly mock time in ruby ci tests ([9ca660b](https://github.com/moderation-api/sdk-ruby/commit/9ca660b7a3fece7435218a33d2ede5bdc7eeb865))

## 2.8.0 (2026-02-23)

Full Changelog: [v2.7.1...v2.8.0](https://github.com/moderation-api/sdk-ruby/compare/v2.7.1...v2.8.0)

### Features

* **api:** api update ([374320d](https://github.com/moderation-api/sdk-ruby/commit/374320d3fa671abf14953e89c7f022445a2cc53d))

## 2.7.1 (2026-02-20)

Full Changelog: [v2.7.0...v2.7.1](https://github.com/moderation-api/sdk-ruby/compare/v2.7.0...v2.7.1)

### Chores

* update mock server docs ([735878b](https://github.com/moderation-api/sdk-ruby/commit/735878be6d703627bc6b6d8c9e5bac9380340139))

## 2.7.0 (2026-02-20)

Full Changelog: [v2.6.1...v2.7.0](https://github.com/moderation-api/sdk-ruby/compare/v2.6.1...v2.7.0)

### Features

* **api:** api update ([4779766](https://github.com/moderation-api/sdk-ruby/commit/477976687b0d43cf7cfc3fd1c69d2327d9ddd1e4))


### Chores

* **internal:** remove mock server code ([6fff870](https://github.com/moderation-api/sdk-ruby/commit/6fff870033a043b5d08560715a1a4bd9c7b3d9ce))

## 2.6.1 (2026-02-07)

Full Changelog: [v2.6.0...v2.6.1](https://github.com/moderation-api/sdk-ruby/compare/v2.6.0...v2.6.1)

### Bug Fixes

* **client:** loosen json header parsing ([58cc470](https://github.com/moderation-api/sdk-ruby/commit/58cc470e748a3b3ff04775cf68ef46e27df719a0))

## 2.6.0 (2026-02-06)

Full Changelog: [v2.5.1...v2.6.0](https://github.com/moderation-api/sdk-ruby/compare/v2.5.1...v2.6.0)

### Features

* **api:** api update ([3f29a05](https://github.com/moderation-api/sdk-ruby/commit/3f29a05c2dcf23a3640f6ec76ca450cd44fcd66c))


### Chores

* **docs:** remove www prefix ([f5b51e1](https://github.com/moderation-api/sdk-ruby/commit/f5b51e17d19b441376cedfeca7fbf7858bbf8fe9))

## 2.5.1 (2026-02-03)

Full Changelog: [v2.5.0...v2.5.1](https://github.com/moderation-api/sdk-ruby/compare/v2.5.0...v2.5.1)

### Bug Fixes

* **client:** always add content-length to post body, even when empty ([22201f0](https://github.com/moderation-api/sdk-ruby/commit/22201f0900c1c285c0900dec155b5e0718ccc035))

## 2.5.0 (2026-01-28)

Full Changelog: [v2.4.0...v2.5.0](https://github.com/moderation-api/sdk-ruby/compare/v2.4.0...v2.5.0)

### Features

* **api:** api update ([ebed85c](https://github.com/moderation-api/sdk-ruby/commit/ebed85ca0318e4c4643525430666cec73ef9b8c1))

## 2.4.0 (2026-01-28)

Full Changelog: [v2.3.0...v2.4.0](https://github.com/moderation-api/sdk-ruby/compare/v2.3.0...v2.4.0)

### Features

* **api:** api update ([6f59d50](https://github.com/moderation-api/sdk-ruby/commit/6f59d503d5316ea4989dc7f2826a760599a9cc0d))


### Chores

* **internal:** update `actions/checkout` version ([6debb55](https://github.com/moderation-api/sdk-ruby/commit/6debb5528f54ceaefc72ffa445a69aa4f30bc4e7))
* move `cgi` into dependencies for ruby 4 ([6aab585](https://github.com/moderation-api/sdk-ruby/commit/6aab585a91f2ac47f2bae66f1e21d03eb6b5b475))

## 2.3.0 (2026-01-02)

Full Changelog: [v2.2.1...v2.3.0](https://github.com/moderation-api/sdk-ruby/compare/v2.2.1...v2.3.0)

### Features

* **api:** api update ([b7e4375](https://github.com/moderation-api/sdk-ruby/commit/b7e4375b627d949a7e9ac5794703793c9da54415))

## 2.2.1 (2025-12-19)

Full Changelog: [v2.2.0...v2.2.1](https://github.com/moderation-api/sdk-ruby/compare/v2.2.0...v2.2.1)

### Bug Fixes

* issue where json.parse errors when receiving HTTP 204 with nobody ([fb1960a](https://github.com/moderation-api/sdk-ruby/commit/fb1960aab2de9c04cdb3985f7d75f503eca0b3b8))

## 2.2.0 (2025-12-18)

Full Changelog: [v2.1.1...v2.2.0](https://github.com/moderation-api/sdk-ruby/compare/v2.1.1...v2.2.0)

### Features

* **api:** api update ([37d5a3d](https://github.com/moderation-api/sdk-ruby/commit/37d5a3d6185eaddfce7a79d9b4799568d694782a))

## 2.1.1 (2025-12-17)

Full Changelog: [v2.1.0...v2.1.1](https://github.com/moderation-api/sdk-ruby/compare/v2.1.0...v2.1.1)

### Bug Fixes

* calling `break` out of streams should be instantaneous ([eda0e72](https://github.com/moderation-api/sdk-ruby/commit/eda0e7289053ab2cd25c0c065c5df69d30d0831f))

## 2.1.0 (2025-12-06)

Full Changelog: [v2.0.1...v2.1.0](https://github.com/moderation-api/sdk-ruby/compare/v2.0.1...v2.1.0)

### Features

* **api:** api update ([4e4acdc](https://github.com/moderation-api/sdk-ruby/commit/4e4acdc4672bc824956fed0c25a1918a8ec719a3))

## 2.0.1 (2025-12-05)

Full Changelog: [v2.0.0...v2.0.1](https://github.com/moderation-api/sdk-ruby/compare/v2.0.0...v2.0.1)

### Documentation

* updated readme ([a824572](https://github.com/moderation-api/sdk-ruby/commit/a8245722455e6486264a86e3e18d4bad516cc2f1))

## 2.0.0 (2025-12-05)

Full Changelog: [v0.0.1...v2.0.0](https://github.com/moderation-api/sdk-ruby/compare/v0.0.1...v2.0.0)

### Features

* **api:** api update ([400d1cc](https://github.com/moderation-api/sdk-ruby/commit/400d1cc55e946cd047ebe6837c64e881f9796120))
* **api:** api update ([34ddc34](https://github.com/moderation-api/sdk-ruby/commit/34ddc3478338af0c07107d739c570bd0cb688215))
* **api:** api update ([7b0c383](https://github.com/moderation-api/sdk-ruby/commit/7b0c38363370d29eeacc1a5e6cecb909c0b16353))
* **api:** manual updates ([aa5e0e6](https://github.com/moderation-api/sdk-ruby/commit/aa5e0e6d3afd7be708d96205d2748a40845b7931))
* **api:** manual updates ([c38719d](https://github.com/moderation-api/sdk-ruby/commit/c38719de057b770b675e67383cc4e5fac1973a9c))
* **api:** manual updates ([e304765](https://github.com/moderation-api/sdk-ruby/commit/e304765ec2028a345bcc3e860f1e7f53ffb30a58))
* **api:** manual updates ([2e5bc4c](https://github.com/moderation-api/sdk-ruby/commit/2e5bc4cfc267ccdfe6d26a9873409856d01ddc5d))
* **api:** manual updates ([667a0b8](https://github.com/moderation-api/sdk-ruby/commit/667a0b81c42ac2f4fd04035386dedf0cf67380ea))
* **api:** manual updates ([ed95ed4](https://github.com/moderation-api/sdk-ruby/commit/ed95ed44d04677ce0699a00d9bfedca7b1a1db8f))
* **api:** manual updates ([495a03b](https://github.com/moderation-api/sdk-ruby/commit/495a03b50318611091d581c0ef3892c44883e391))
* **api:** manual updates ([a17bf98](https://github.com/moderation-api/sdk-ruby/commit/a17bf98e0d126505db304b1d316812a42ccd2a81))
* **api:** manual updates ([f20d9aa](https://github.com/moderation-api/sdk-ruby/commit/f20d9aaa79b9d5b043a07bcc133bbdcd930c25c7))
* **api:** manual updates ([6dc2d9d](https://github.com/moderation-api/sdk-ruby/commit/6dc2d9d4c46a7b4c0fed2a5e2b5821c951e5ccdf))
* **api:** removed deprecated moderate endpoints ([5b163bc](https://github.com/moderation-api/sdk-ruby/commit/5b163bc4faf3fc881ea176aef9c58cef265943fe))


### Chores

* configure new SDK language ([22d6295](https://github.com/moderation-api/sdk-ruby/commit/22d6295c55898708f8e39df213365f37ad17f075))
* update SDK settings ([492eccb](https://github.com/moderation-api/sdk-ruby/commit/492eccbceb612aef715d3f9c295882c1e5bd5961))
