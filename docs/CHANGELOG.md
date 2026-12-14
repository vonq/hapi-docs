---
id: changelog
title: Changelog
description: Chronological record of public HAPI documentation and API changes.
category: resources
---

# Changelog

## 2026-12-14
### Fixed
- `orderedProductsSpecs[].jobBoardLink` on `GET /campaigns` and `GET /campaigns/{campaignId}` is no longer declared `format: uri`. The value is free text: usually a link to the job ad or the job board's homepage, but it can be empty or text that is not a URL, and links longer than 1024 characters are cut off. Generated clients that validated it as a URI failed on these values; treat it as a string and check it is a URL before linking to it.

## 2026-12-04
### Changed
- `settings.allow_duplicate_applies` on `POST /v3/screening/jobs/` now defaults to `false`. It controls whether the same candidate (same CV) can apply more than once through the job's public screening URL (`job_screening_url`). Send `true` to keep accepting repeat applications there. Applications sent through `POST /v3/screening/jobs/{job_id}/applications/` are not deduplicated. Applies to new jobs only.

## 2026-12-03
### Added
- `externalJobId` on the Direct Apply webhook, for a campaign VONQ created from your job feed: the id of the job in your feed, so you can match the application to your job. It is on the application and on each separately sent file, and is left out for campaigns you order through the API. See [Direct Apply Webhooks](guides/10-direct-apply/webhooks.md#payload-structure).

## 2026-11-25
### Added
- [Recipe: Batch Ordering](recipes/10-batch-ordering.md): promote several jobs at once from your ATS. One order per job, each validated, placed in one call where all are created or none is, then followed and taken offline with one batch id. Covers when to offer it, mapping results and errors back to jobs by position, recovering from timeouts, prefilling each job with SmartFill, copying requirement answers between jobs, and test scenarios `BAT-01` to `BAT-12`.

## 2026-11-20
### Added
- `posting_requirements_checksum` and `posting_requirements_facets_checksum` on `GET /products/{product_id}/specs/`, `GET /products/channels/mocs/{id}/` and the contract responses. Store them with the facets you fetched and fetch the specs again on a schedule: when a checksum changes, the job board changed its posting requirements, so diff the new `posting_requirements` and update your form. The facets checksum ignores option lists. Both values are opaque and scoped to your account, customer and endpoint. See [Facets-Detecting Spec Changes](guides/07-posting-requirements/facets.md#detecting-spec-changes).

### Changed
- Validation and ordering now check `postingRequirements` keys against the job board's facets. An unknown key, such as one the board removed, is logged and the request still passes. Your VONQ Account Manager can turn on rejection for your account, so the validation returns "This posting requirement does not exist for this job board. Fetch the current specs." on that key.

## 2026-11-16
### Changed
- **Breaking:** `posting_duration_days` on contracts and `postingDurationDays` on ordered products accept `-1` or 7 to 180 days; the maximum was 365. Job boards take postings offline after 180 days at the latest, so a longer duration was never applied. Requests above 180 return `400` (`posting_duration_days_range` on orders). Existing contracts set above 180 were lowered to 180.

### Added
- `POST /v3/campaigns/batch/`, `GET /v3/campaigns/batch/{batch_id}/` and `PUT /v3/campaigns/batch/{batch_id}/cancellation/` - order up to 20 campaigns in one call, created together or not at all, then follow and cancel them with one batch id. Each campaign is the body of a single order; validate each one first, since a batch does not run the job boards' checks. See [Batch Ordering](guides/08-campaigns/batch-ordering.md).

## 2026-11-05
### Added
- [Recipes](recipes/01-introduction.md): screen-by-screen guides for implementing an ATS integration, written so a coding agent can follow them. They cover customer accounts, job to vacancy, channel selection, job board connections, the posting requirements form, checkout, campaign tracking and end-to-end testing. Each recipe lists the calls per screen, what to store, integration variants, rules, and test scenarios with stable IDs.

### Fixed
- The OpenAPI schema now passes OpenAPI Generator validation: the `json` part of multipart Direct Apply and Screening webhooks is declared where generators expect it.
- `POST /campaigns/order` documents what the endpoint returns: `200` with `{"errors": {}, "has_errors": false}` for a valid `validateOnly` call, and `400` for validation errors in either of their two shapes (top-level field errors, or `errors` with `has_errors: true`). It never returned `422`; duplicate submissions also return `400`, and `loose=true` on an account without loose validation returns `403`. `validateOnly` is read by presence, so `validateOnly=false` also only validates.
- `postingRequirements` and `postingRequirementsLabels` are free-form objects keyed by facet name; the schema listed placeholder fields only.
- `allowsRemoteWork` accepts `0`, `1`, `"0"`, `"1"` and `"hybrid"`; the schema allowed integers 0 and 1 only.
- `postingDurationDays` on ordered products accepts `-1`; the schema set a minimum of 7.
- `PATCH /contracts/single/{contract_id}/` no longer shows a default for `posting_duration_days`, so generated clients stop sending `-1` on every update. An omitted value keeps the current one.
- `jobBoardLink` on the sandbox status simulation (`PATCH /campaigns/{campaignId}/edit`) is one nullable string instead of a `oneOf` of two strings.

## 2026-11-04
### Changed
- Screening chats now run in the language of the job description, as the guides already stated. Jobs were previously always created in English. Applies to new jobs only: Dutch, English, French, German, Portuguese and Spanish are detected, and anything else falls back to English.
- **Breaking:** `screened_score` and the `overall_score`, `knockout_score` and `interview_score` in `screening_evaluation` now use a 0 to 250 scale instead of 0 to 100, in API responses and webhooks, so they match the dossier PDF. The scale is not a percentage. Existing applications moved to it too, so review any score thresholds in your integration.
- Corrected the screening guides. A `screened_timeout` application can carry a score and dossier based on what was collected before the deadline. The deadline has no buffer for mid-conversation candidates. Candidates can be asked a requirement's `question`. Job events are on for new accounts.

## 2026-11-02
### Added
- `settings.knockout_difficulty` and `settings.interview_difficulty` on `POST /v3/screening/jobs/` - choose how many knockout questions the AI may ask each candidate (`quick`, `medium` or `comprehensive`, up to 1, 3 or 5) and which interview question set the interview agent asks (`EASY`, `MEDIUM` or `HARD`). Leaving them out keeps `quick` and `MEDIUM`, as before.
- `PATCH /v3/screening/jobs/{id}/settings/` - change either difficulty once `requirements_ready_at` is set. A new interview difficulty swaps in the AI's question set for it, and each difficulty keeps its own edited questions. See [Screening-Jobs & Applications](guides/11-screening/jobs-and-applications.md).

## 2026-10-30
### Added
- `generator.outputs` on `POST /v3/smartfill/posting-requirements/` - ask an AI ad generation for its text alone (`["text"]`), so no picture is rendered for a recruiter who brings their own, or for pictures alone (`["media"]`), each arriving as an alternative with empty `values`. Left out, both are made as before. See [AI Ad Creatives-Text or Pictures Alone](guides/07-posting-requirements/ai-ad-creatives.md#text-or-pictures-alone).

## 2026-10-22
### Added
- Finnish (`fi`), Swedish (`sv`) and Norwegian (`no`) as partially supported languages: accepted in `Accept-Language` and returned as `fi_FI`, `sv_SE` and `no_NO` entries in taxonomy `name` arrays. Values not yet translated fall back to English.

## 2026-10-19
### Changed
- Loose validation on Marketplace orders: `?loose=true` may omit only `postingDetails.yearsOfExperience`, `targetGroup.seniority` and `targetGroup.educationLevel`. `targetGroup.industry`, `targetGroup.jobCategory` and `postingDetails.workingLocation.addressLine1` must be sent on Marketplace orders. Job Post orders are unchanged. See [Vacancy Fields-Loose Validation](guides/08-campaigns/vacancy-fields.md#loose-validation).
- Fixed the mixed-campaign scenario, which still said mixed campaigns use the union of both loose-validation lists. They use the intersection, as announced on 2026-09-17.

## 2026-10-06
### Changed
- Direct Apply and Screening webhooks in single multipart mode, including forced multipart, now send the `json` part with `Content-Type: application/json`. It previously had no type, so endpoints that bind parts by content type rejected it; endpoints that read the field as text are unaffected. The multipart callbacks declare it as `encoding.json.contentType`. See [Direct Apply-Webhooks - Endpoint Reference](guides/10-direct-apply/webhooks.endpoints.md#mode-1-single-multipart-request).

## 2026-09-24
### Added
- AI ad creatives. A product whose posting requirements include a `GENERATOR` facet can have HAPI write complete adverts for it: create a task on `POST /v3/smartfill/posting-requirements/` naming the facet in `generator`, then poll for `generator.alternatives`, each with its copy and, when the facet declares `media`, a picture. Enabled per partner by your VONQ Account Manager. See [AI Ad Creatives](guides/07-posting-requirements/ai-ad-creatives.md).
- `jobs` on `POST /v3/smartfill/posting-requirements/` - run the form fill (`fill`), the ad generation (`generator`), or both. Left out, a request carrying a `generator` runs both and one without runs the fill, so existing requests are unaffected.
- `generator.count` - ask a run for fewer alternatives than the facet declares. More than the facet's `count` is rejected with `400`.
- `status` on `GET /v3/smartfill/posting-requirements/{task_id}/` covers every job the task was asked for. A task asked only for the fill reports the fill's status.

## 2026-09-17
### Added
- Six more vacancy fields can be omitted with `?loose=true`: `postingDetails.employmentType`, `postingDetails.organization.name`, `postingDetails.organization.companyLogo`, `postingDetails.workingLocation.postcode`, `.city` and `.country`. See [Vacancy Fields-Loose Validation](guides/08-campaigns/vacancy-fields.md#loose-validation).
### Changed
- Mixed campaigns now use the intersection of `loose_validation.marketplace.fields` and `job_post.fields` instead of the union. Unresolvable products in `orderedProducts` disable loose validation for that request.

## 2026-09-09
### Changed
- `requirements` on `POST /v3/screening/jobs/` is gone. The AI writes a job's requirements from its description, so a job now starts with none and a `requirements` array sent at creation is ignored. Add your own with `POST /v3/screening/jobs/{id}/requirements/` once `requirements_ready_at` is set.
### Added
- `POST /v3/screening/jobs/{id}/requirements/` and `DELETE /v3/screening/jobs/{id}/requirements/{requirement_id}/` - add a requirement to a job, or delete one together with the interview questions assessing it. On add, `summary` and `question` are required; `description` is optional and is left empty when you omit it.
- `POST /v3/screening/jobs/{id}/interview-questions/` and `DELETE /v3/screening/jobs/{id}/interview-questions/{question_id}/` - add an interview question for one requirement (a requirement holds a single question), or delete one. Deleting a question leaves its requirement in place.
- What you add is used as written: the AI does not rewrite it, does not generate interview questions for a new requirement, and sends no further `ai_requirements_ready` webhook. All four endpoints are available once `requirements_ready_at` is set. See [Screening-Jobs & Applications](guides/11-screening/jobs-and-applications.md).

## 2026-09-01
### Added
- `PATCH /v3/screening/jobs/{id}/requirements/` and `PATCH /v3/screening/jobs/{id}/interview-questions/` - reword a job's requirements and interview questions once `requirements_ready_at` is set. Send only the entries you are changing, each with its `id`; omitted entries and fields keep their stored values, so entries cannot be added or removed. Only applications created after the change are assessed against the updated wording. See [Screening-Jobs & Applications](guides/11-screening/jobs-and-applications.md).
### Changed
- `requirements[].source` now reads `"customer"` for requirements you edited as well as ones you supplied at job creation; `"ai"` means AI-generated and untouched.

## 2026-08-27
### Added
- `notifications` object on `POST /campaigns/order`. Set `notifications.webhookUrl` to override the account-level campaign webhook callback URL for that campaign only. New schema `CampaignNotifications`. See [Campaign Webhooks-Per-Campaign Webhook URL](guides/08-campaigns/webhooks.md#per-campaign-webhook-url).

## 2026-08-17
### Added
- `ordering_source` on products (`GET /products/search/`, `/products/single/{product_id}/`, `/products/multiple/{products_ids_or_portfolio_id}/`) identifying why a product was promoted to the top of the results: `favorite` (promoted by `injectFavorites`), `top_ordered` (promoted by `injectTopOrdered`), or `null` when the product was not promoted. Use it to label promoted rows without implying they match the search filters. See [Marketplace](guides/05-products/02-marketplace.md).

## 2026-08-11
### Added
- Opt-in **job event webhooks** for screening (`type: "job_event"`). First event: `ai_requirements_ready`, sent once the AI finishes expanding a job's screening requirements. See [Screening-Webhooks](guides/11-screening/webhooks.md#job-events).
- `requirements` (list of `id`, `summary`, `description`, `question`, `source`) and `requirements_ready_at` on `GET /v3/screening/jobs/{id}/`.
- `interview_questions` (list of `id`, `question`, `requirement_summary`) on `GET /v3/screening/jobs/{id}/` and on the `ai_requirements_ready` job event payload - the questions the AI interview agent asks, available at the same time as the final `requirements`. Empty for jobs where the interview agent is disabled.
- `requirements_ready` boolean filter on `GET /v3/screening/jobs/`.

## 2026-07-29
### Added
- `hasProductSpecs` and `features` filters on `GET /products/search/`.

## 2026-07-07
### Added
- `is_favorite` boolean on products (`GET /products/search/`, `/products/single/{product_id}/`, `/products/multiple/{products_ids_or_portfolio_id}/`) indicating whether the authenticated user has favorited the product.
- `settings.duration_days` field (integer, 1–365, default 60) on `POST /v3/screening/jobs/` and `GET /v3/screening/jobs/{id}/` - number of days the screening job stays active before it expires.
### Changed
- Direct Apply now accepts applications without a `lastName` (single-name candidates, e.g. from SEEK) and without attachments (boards may not require a resume). Webhook consumers should not assume either is present: only `firstName` and `emailAddresses` are guaranteed. See [Direct Apply-Webhooks](guides/10-direct-apply/webhooks.md).
- Documented file-less delivery: applications without files arrive as a single `application/json` POST in every file delivery mode; forced multipart delivery can be enabled per ATS.

## 2026-06-19
### Added
- `?loose=true` on the campaign edit endpoint (`PUT /campaigns/{campaignId}/edit`): vacancy fields listed in `settings.campaigns.loose_validation` may be omitted from the edit payload, matching the ordering endpoint (where loose validation has been available since launch). Without it, the edit endpoint requires every vacancy field-even those omitted at ordering time. Returns `400` if used before the account is enabled for loose validation. See [Campaign Editing-Loose Validation](guides/08-campaigns/editing.md#loose-validation).
### Changed
- Documented the `?loose=true` query parameter on the campaign validation endpoints (`POST /campaigns/validate-vacancy-info/`, `POST /campaigns/validate-campaign/`, and the `POST /campaigns/order?validateOnly=true` dry-run). When enabled for the account, vacancy fields listed in `settings.campaigns.loose_validation` may be omitted; using it without the account enabled returns `400`. See [Campaign Validation](guides/08-campaigns/validation.md#loose-validation).

## 2026-06-11
### Changed
- `GET /v3/ats/atsuser/me/` now documents typed `settings.campaigns` fields instead of a free-form object: `duplicate_hash_prevention_minutes`, `enable_weekly_working_minutes`, `job_marketing_editing`, `validate_description_html_tags`, and `loose_validation` (the `job_post` / `marketplace` fields that may skip strict validation).

## 2026-06-08
### Added
- `features` object on products (`GET /products/search/`, `/products/single/{product_id}/`, `/products/multiple/{products_ids_or_portfolio_id}/`) exposing product feature flags. Currently includes `direct_apply` (`n/a` | `optional` | `mandatory`).
- New schemas `ProductFeatures` and `DirectApplyEnum`.

## 2026-05-25
### Changed
- Schema examples now use deterministic placeholder UUIDs, `development@vonq.com`, and example/acme URLs instead of real-looking partner, campaign, wallet, product, and job values.
- The schema now marks `ATSPublicSettings.ai_suggestions` as deprecated, clarifies wallet and billing-portal operation text, uses `Resource - Action` operation summaries, declares authentication for campaign takedown, and removes stale Stoplight v1 links from campaign descriptions.
- Documentation now centralizes supported `Accept-Language` values in API Overview, link guide references to that section, and restores Wallets & Payments details from the legacy guide for direct charge ordering, billing portal expiry, payment iframe sizing, negative-balance top-ups, and refunds.

## 2026-05-13
### Removed
- `ats_user_jwt_allow_renewal` field from `ATSSSetting`; `GET /v3/ats/atsuser/me/` now exposes only `ats_user_jwt_expiration` under `settings`.
### Changed
- `GET /v3/ats/atsuser/me/` now references `PublicAuthenticatedATSUser` in the schema instead of the internal `ATSUserAuthenticated` component; the documented response fields are unchanged.
- Product endpoint descriptions were clarified for `GET /products/search/` and `GET /products/single/{product_id}/`, including the updated bulk-retrieval path `/products/multiple/{products_ids_or_portfolio_id}/`.

## 2026-05-08
### Added
- `PATCH /campaigns/{campaignId}/edit` - sandbox-only endpoint to simulate campaign and ordered-product status transitions. Useful for exercising webhook handlers and status-driven UI without waiting for real job board responses. Blocked in production. See [Status & Lifecycle](guides/08-campaigns/status.md#sandbox-status-simulation).

## 2026-05-04
### Removed
- `force_knockout_enabled` field on `ScreeningJobSettings` (knockout is now always enabled). Affects `POST /v3/screening/jobs/`.
### Changed
- `injectFavorites` and `injectTopOrdered` query parameters on `GET /products/search/` are now triggered by `offset=0` (rather than "page 1"). When enabled, the promoted products are excluded from the regular paginated result stream.
- The schema for `GET /products/multiple/{products_ids_or_portfolio_id}/` now documents the existing paginated response envelope (`count`, `next`, `previous`, `results`, optional `facets` and `debug`) instead of a single product object.

## 2026-04-30
### Added
- `notes` field (max 2000 characters) on `ScreeningJobInfo` for `POST /v3/screening/jobs/` and `GET /v3/screening/jobs/{id}/`.
- `force_knockout_enabled` boolean (default `false`) on `ScreeningJobSettings` for `POST /v3/screening/jobs/`. _(Removed again on 2026-05-04 - see above.)_
### Changed
- `notes` on `ScreeningJobCreateData` is now bounded to 2000 characters.

## 2026-04-28
### Added
- `sortBy` query parameter on `GET /products/job-titles/`: accepts `relevance` (default), `frequency.asc`, `frequency.desc`, `name.asc`, `name.desc`.
### Changed
- `channel_id` and `contract_id` in `SmartfillPostingRequirementsDetail` are now nullable, supporting HAPI Job Marketing flows without a contract.

## 2026-04-22
### Added
- `injectFavorites` (boolean) query parameter on `GET /products/search/`: prepends the authenticated ATS user's favorite products to page 1 of the results.
- `injectTopOrdered` query parameter on `GET /products/search/`: prepends the user's top-ordered products for a given window (`1w`, `1m`, `6m`, `12m`) to page 1.
### Changed
- `channel_id` and `contract_id` in `SmartfillPostingRequirementsDetail` are now read-only strings (previously required UUID-format input), allowing Smartfill use on Job Marketing without a contract.
- `GET /products/multiple/{products_ids_or_portfolio_id}/` now rejects requests that also pass `products_ids_or_portfolio_id` as a query parameter; pass it only in the URL path.

## 2026-04-15
### Added
- Product Favorites endpoints (ATS-user authenticated):
  - `GET /v3/products/favorites/` - list favorite product IDs for the authenticated ATS user
  - `POST /v3/products/favorites/` - add a product to favorites
  - `DELETE /v3/products/favorites/{product_id}/` - remove a product from favorites
- New schemas: `ProductFavorite`, `ProductFavoriteCreate`, `ProductFavoriteCreateRequest`.
- `GET /products/multiple/{products_ids_or_portfolio_id}/` now also accepts:
  - `favorites` - returns the authenticated user's favorite products
  - `orders-top-{1w|1m|6m|12m}` - returns the user's most-ordered products for a time window
  - a Portfolio Selector UUID - returns products belonging to a pre-configured selector
### Changed
- Path-parameter names were clarified in the schema with no behavioral change. The documented paths now use:
  - `/products/multiple/{products_ids_or_portfolio_id}/`
  - `/products/delivery-time/{products_ids}/`
  - `/contracts/multiple/{contracts_ids}/`
  - `/contracts/posting-requirements/{channel_id_or_contract_id}/{posting-requirement-name}/`
  - `/igb/contracts/groups/{group_idx}/`
  - `/v3/smartfill/posting-requirements/{task_id}/`
  - `/v3/smartfill/product-search-filters/{task_id}/`
  - `/v3/smartfill/vacancy-fields/{task_id}/`
- Improved descriptions for the multiple-products endpoint (documents the new `favorites`, `orders-top-*`, and portfolio-selector inputs) and Product Favorites endpoints.

## 2026-04-10
### Added
- Initial publication of the **v2 API schema** at `schema/build/public.json` (OpenAPI 3.0.3, ~71 paths, ~228 component schemas). Endpoint coverage now includes:
  - **Campaigns** - listing, retrieval, ordering, status, editing, cancellation, product-cancellation, and validation (`/campaigns`, `/campaigns/{campaignId}`, `/campaigns/order`, `/campaigns/{campaignId}/edit`, `/campaigns/{campaignId}/cancellation`, `/campaigns/{campaignId}/product_cancellation`, `/campaigns/{campaignId}/status`, `/campaigns/validate-*`)
  - **Contracts** - CRUD, listing, multiple, posting requirements, contract groups (`/contracts/...`, `/igb/contracts/groups/...`)
  - **Products** - search, single, multiple, specs, facet options, delivery time, channel MOCs, taxonomy filters (`/products/...`, `/products/channels/mocs/...`)
  - **Taxonomy** - education levels, seniority (`/taxonomy/education-levels`, `/taxonomy/seniority`)
  - **ATS Users** - CRUD, JWT issuance, profile, settings (`/v3/ats/...`)
  - **Screening** - jobs and applications, with attachments and dossiers (`/v3/screening/jobs/...`)
  - **CPA+** - campaign applications and attachment downloads (`/v3/cpacampaigns/{hapi_campaign_id}/applications/...`)
  - **Smartfill** - posting requirements, product-search filters, vacancy fields (`/v3/smartfill/...`)
  - **Wallets & Payments** - wallet creation, billing portal, top-up (`/wallet/...`)
  - **Apply / Direct Apply** - application feedback (`/v3/apply-applications/application-feedback/`)

## 2026-04-02
### Changed
- `postingDetails.workingLocation.allowsRemoteWork` now also accepts the string `hybrid`

## 2025-12-10
### Added
- Italian and Spanish as partially supported languages

## 2025-08-21
### Changed
- Smartfill for posting requirements now returns standardized data types

## 2025-06-04
### Added
- Metadata for campaigns and campaigns ordered products
- CPA+ endpoints for applications, CPA+ info in product and ordered product

## 2025-05-08
### Added
- Taxonomy details in the response for Smartfill Vacancy Fields
### Changed
- Providing unsupported image types for `postingDetails.organization.companyLogo` in "Order a new Campaign" endpoint and the campaign validation endpoints now triggers a validation error

## 2025-04-23
### Added
- Added Smartfill endpoints for product search filters

## 2025-04-05
### Changed
- `salaryIndication.from` and `salaryIndication.to` in the Campaign's payload now support decimal values.

## 2025-03-03
### Changed
-  Smartfill character limit has been increased from 10,000 to 20,000 characters per context type.

## 2025-02-25
### Added
- On demand, if the campaign is not in a cancellable state, the campaign cancellation endpoint will return a bad request response.

## 2024-11-18
### Added
- Added `isBundle` filter to `/products/search/` endpoint

## 2024-10-21
### Added
- Added `weeklyWorkingMinutes` as alternative to `weeklyWorkingHours` in the Campaign's `PostingDetails` object

## 2024-10-11
### Added
- Added Smartfill endpoints.

## 2024-08-14
### Added
- Added French as a partially supported language.

## 2024-05-29
### Changed
- `postingDetails.salaryIndication` is no longer required.

## 2024-05-07
### Added
- `labels` property for contract listing endpoint

## 2024-03-14
### Added
- `hourly` as option to `postingDetails.salaryIndication.period` for `/campaigns/order` endpoint

## 2024-01-17
### Changed
- `postingDetails.contactInfo.phoneNumber` now has a maximum length, 40 characters

## 2023-10-16
### Added
- new channel type: `product_bundle`
- new property for the product: `bundle_products_ids`

## 2023-09-21
### Added
- new endpoint that allows taking individual products offline within a campaign

## 2023-08-15
### Added
- add labels for campaign ordering and filtering
- campaign editing
- add posting duration days
- expose message in facets payload
- add autocomplete support (lazy load) for HIER and SELECT facets

## 2023-06-05
### Added
- `direct_charge` as possible value for campaign `paymentMethod`
- the Payment Widget can now receive a `campaignId` as parameter

## 2023-06-01
### Added
- Allow custom posting expiry during campaign ordering for mc products

## 2023-05-12
### Changed
- When creating a wallet, the `customerName` field is optional.

## 2023-05-09
### Added
- `missing_billing_keys` wallet parameter

## 2023-05-02
### Added
- product prices can be shown in AUD.
- `currency` as optional parameter when creating a wallet.
- `min_topup`, `max_purchase_order`, `max_outstanding_balance` wallet parameters

### Removed
The `amount` parameter of the Top-Up Iframe `/wallet/topup.html`

## 2023-04-27
### Changed
- `statusDescription` may now contain a standardized error message.
### Added
- `statusSolution` and `statusRawError` fields for the `/campaigns/{campaignId}/status`, `/campaigns` and `/campaigns/{campaignId}` endpoints.

## 2023-02-03
### Changed
- Deprecated `amount` parameter of the Top-Up Iframe `/wallet/topup.html`

## 2022-10-11
### Changed
 - List autocomplete values for posting requirement can now receive multiple terms in payload for certain types of posting requirements

## 2022-09-29
### Added
 - pagination parameters for Retrieve Multiple Products endpoint

## 2022-09-01
### Added
 - campaign common fields validation
 - campaign full payload validation
 - campaign product posting validation

### Changed
 - error response object shape changed for contracts creation
 - added requires property on facet options

## 2022-08-18
### Added
- Channel and Contract channels logos
- Autocomplete endpoint for facets and contracts

### Changed
- mc_only products can be fetched via `/products/single/{{product_id}}/` too
- improved the response for errors during contract creation
- removed contract_credentials_is_oauth from the channels endpoints
- remove credentials from the posting_requirements for auto-complete facets


## 2022-08-10
### Added
- Users must accept terms of service before being able to top-up a wallet

## 2022-08-08
### Changed
- Added contracts group support


## 2022-07-18
### Added
- Minimum top-up amount for wallets

## 2022-06-06
### Added
- Allow setting an alias during contracts creation
- Added display rules for channel facets
- Payments


### Changed
- Single contract per channel limitation was removed

## 2022-03-07
### Added
- Adding new endpoint to retrieve MC channels

## 2022-02-21
### Added
- Adding information about products statuses to the Check campaign status response

## 2021-12-01
### Added
- Adding support for multi-posting


## 2021-09-09
### Added
- Adding flag allowsRemoteWork in campaign posting details working location

## 2021-08-10
### Added
- Adding new productId field in campaign postings objects

## 2021-06-29
### Added
- Adding new time to setup response field for products.

## 2021-03-24
### Added
- Products can now be sorted by recency.
- Salary ranges can now specify a currency.

## 2021-03-15
### Added
- Specify salary expects integers

## 2021-03-12
### Added
- Adding audience_group to products response

## 2021-02-22
### Added
- Adding square and rectangle logo urls to products response

## 2021-02-18
### Added
- Adding new multiple products detail endpoint

## 2021-02-03
### Added
- Adding durationPeriod for each order's product

## 2020-12-02
### Added
- Adding duration and jobBoardLink for each order's product

## 2020-12-01
### Added
- Adding new product order endpoint

## 2020-11-26
### Added
- Adding status and deliveredOn for each order's product

## 2020-11-20
### Remove
- Data requirements section removed from documentation

## 2020-10-26
### Changed
- Changed the Contact Information in Posting details from mandatory to optional

## 2020-09-22
### Added
- Adding UTM parameters optionally for each order's product

## 2020-09-21
### Changed
- Rate limits documented

## 2020-07-08
### Changed
- Fixed documentation of `CampaignOrder`.`orderedProducts` from array[integer] to be array[string]
- Changed single product [/portfolio/{productId}] endpoint's parameter `productId` to accept string instead of integer

## 2020-04-06
### Changed
- Updated dependencies
- Fix that SalaryIndication 'from' could be a negative number
- Get 'cta-clicks' from Clickdata instead of unique visitors

## 2020-03-30
### Added
- Retrieve Clickdata from Data Web Services
- Clickdata cronjob for all campaigns

### Changed
- Simplify updating of product names from product portfolio

## 2020-03-23
### Added
- Integration test for Campaign service
- Domain model for Click Data
- Add campaign performance clicks to response data

### Changed
- Convert invalid UUID to 400 errors
- Use prefix for Redis keys
- Add throttling back to sandbox

## 2020-03-16
### Added
- Create API token from dashboard

### Changed
- Disable rate limiting in sandbox
- Don't serve robots.txt
- Default datetime for migrations so required datetime fields don't break
- use lowercase postcode for API

## 2020-03-09
### Added
- Add Partner name to Slack notification
- Add API Team Partner Id to sandbox to filter internal testing

### Changed
- Coding standards updated
- Base Docker image updated

### Fixed
- Salary Range should allow to and from to be equal

## 2020-03-02
### Added
- Dashboard for viewing campaign statistics in the API
- Track imported campaigns
- Add US and Canada regions to Region taxonomy
- Generated API tokens for US partners

### Changed
- Updated dependencies
- Show campaign details
- Ensure SalaryRange 'from' is less than 'to'
- Production and Sandbox settings
- Support sandbox campaign service for APITEAM

## 2020-02-24
### Added
- Added request ID to the headers when dispatching to the Campaign Service

### Changed
- Updated dependencies

## 2020-02-17
### Added
- Added more info when getting a 400 from CS
- Added error responses to API Documentation

### Changed
- Set default timezone
- Map the Recruiter Id in Marketplace to Recruiter ExternalID in Campaign Service
- Map Marketplace CompanyId to CampaignService ExternalCompanyId
- More consistent error responses

### Fixes
- Added microseconds to datadog link
- Better handling of Campaign-Service error response
- Fixed logic for Time To Process

## 2020-02-10
### Added
- Added documentation about code style linter

### Changed
- Disable basic auth on /health endpoint
- Remove Traefik configuration
- Clean up old debug code

### Fixes
- Fix incorrect link for Datadog logs
- Use UTC datetime everywhere

## 2020-02-03
### Added
- Announce new orders to Marketplace API Slack channel
- Additional information in API documentation
- Added Cancel Campaign endpoint

### Changed
- Upgrade to PHP 7.4.2
- The CampaignService now accepts the EmploymentType
- Move additional variables to AWS secrets

## 2020-01-27
### Added
- Added Campaign Details endpoint
- Added ORM integration tests
- Added code style checks for configuration files

### Changed
- Always return JSON for all responses
- Updated Symfony to 5.0.3
- Improved deployment environment setup and logging
- Use AWS for application secrets instead of hard-coded variables

### Fixes
- Fixed wrongly mapped Taxonomy
- Fixed incorrectly mapped serializer

## 2020-01-20
### Added
- Multiple Employment Types
- Retry mechanism for internal sending of orders
- Production keys for production users
- Campaign Status
- Specific Campaign Status endpoint for Partners to check status of a campaign

### Changed
- Moved beta keys to sandbox environment
- Store price per product in an order

## 2020-01-13
### Added
- Automatically process orders from Marketplace

### Fixes
- Fixed a wrongly mapped price field

## 2020-01-06
### Added
- Better logging of orders

### Changed
- Upgraded to latest framework version

## 2019-12-30
### Added
- Added sandbox environment
- Added automatic provisioning of sandbox
- Separate data flow for production and sandbox

## 2019-12-23
### Fixes
- An empty list of campaigns now returns the correct offset for pagination

## 2019-12-16
### Changed
- WorkingHours no longer requires `from` field to be required
- Recruiter Info now only has the `name` field required

## 2019-12-09
### Added
- Use production settings on production server

## 2019-12-02
### Changed
- Taxonomy is now correctly mapped

## 2019-11-25
### Changed
- CampaignID is now UUID5

### Fixes
- Wrongly mapped Education Level
- Updated framework to latest version

## 2019-11-18
### Added
- Added totalPrice of a campaign to an ordered campaign
- Added automatic import of the Taxonomy

### Changed
- Use actual real life data for Portfolio
- Use actual real life data for Taxonomy

## 2019-11-11
### Added
- Added locking mechanism for migration
- Added automatic import of the Portfolio

### Changed
- Updated base images for application

### Fixes
- Fixes security issues from dependancy
- Fixes migration script

## 2019-11-04
### Added
- Added API_VERSION_ID to response to see which version of the API is used
- Added TimeToProcess field in product output to show how long a product takes to get published
- Made DB ready for production
- Added automatic publishing of Documentation

### Fixes
- Fixes an issue with generating documentation

## 2019-10-28
### Added
- Added the Changelog to the API Documentation

## 2019-10-21
### Added
- Import functionality to use the Portfolio Service to fulfill the local Product Storage
- Ability to import the full portfolio from another source or a single product if needed
- Adds a DB implementation for the local Portfolio Storage

### Changed
- Updated dependencies to the latest versions
- Improved the way the dev environment sets the db initially
- Upgraded the Base image we use for deploy our webservices

## 2019-10-21 - Portfolio Service
### Added
- A Build definition for the export/import script as a container
- Product Logos now contain a generated ID
- The initial dumps to start development on the Taxonomy for Portfolio Service

### Changed
- Updated dependencies to the latest versions
- Updated the Taxonomy results documentation

### Fixes
- A Production error when certain files were not available after deploying
- Export/Import script DSN parsing behaviour
- Upgraded the Base image we use for deploy our webservices

## 2019-10-14
### Added
- Specific tags for the different services for ease of consumption in our Logging Management Platform
- **Added another potential Alpha Partner**
- CI/CD pipeline reports status in Slack

### Changed
- Improved the Service deployment definition for ease of creation and modification of the service
- Updated dependencies to the latest versions

## 2019-10-14 - Portfolio Service
### Added
- Endpoint to export Portfolio Information to the Marketplace API
- Specific tags for the different services for ease of consumption in our Logging Management Platform
- Filters to avoid blacklisted products to be shown in the Portfolio Service

### Changed
- Improved the Service deployment definition for ease of creation and modification of the service
- Portfolio entries will convert prices in GBP to EUR automatically
- Database export/import script deployed as a container to be executed in production

## 2019-10-07
### Added
- Support for ElasticSearch data stores
- Monitor to check Marketplace API errors in real time
- **Added another possible Alpha Partner to the enabled ones**

### Changed
- Upgraded the Base image we use for deploy our webservices
- Updated dependencies to the latest versions

## 2019-10-07 - Portfolio Service
### Added
- Deployment script for the Portfolio Service

### Changed
- Updated the MySQL we're using in dev and prod to version 8.0
- Updated dependencies to the latest versions
- Improved the Database export/import script for Portfolio Service
- Improved error handling of Portfolio Service for when the application isn't started yet
