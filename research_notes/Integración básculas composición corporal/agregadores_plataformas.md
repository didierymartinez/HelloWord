# Health-data aggregators and on-device health platforms for ingesting smart-scale body-composition data (status as of Dec 2026)

Scope: aggregators (Terra, ROOK, Junction/Vital, Thryve, Spike, Sahha, Validic, Open Wearables) and platforms (Apple HealthKit, Google Health Connect, Samsung Health SDK, Google Fit deprecation), for a fitness/personal-training app that wants weight, BMI, % fat, muscle mass and similar data from many scale brands. Prices are in USD unless the vendor publishes only EUR. All pricing pages were fetched in Dec 2026 unless noted.

---

## 1. Aggregator pricing (per active/connected user, minimums, free tiers, startup plans)

### Takeaway
Every commercial aggregator has a monthly floor of roughly $300–$500. Junction Launch ($300/mo, up to 500 users) is the cheapest entry. ROOK, Thryve and Sahha publish user-tiered plans, and Terra bills by credits. Validic and the Spike Enterprise tier are sales-only. Open Wearables is MIT-licensed and free apart from your own hosting.

### Cited Findings

**Terra (tryterra.co)**
- Quick Start plan: "From $499 / month" billed monthly, or $399/month billed annually. It includes 100,000 Unified API credits/month, and unused credits do not roll over — [Terra pricing](https://tryterra.co/pricing)
- Billing is per active authentication, not per user. "An active authentication (one data source for one end user) costs 200 credits per month." The first 400 events per active authentication per month are free, and each extra event costs 0.5 credits — [Terra pricing](https://tryterra.co/pricing)
- Overage starts at $0.005/credit, and the per-credit price drops at higher tiers (tier prices not published). New customers may get a one-time refund for an unexpectedly large bill in their first 6 months ("Usage Spike Protection") — [Terra pricing](https://tryterra.co/pricing)
- Quick Start includes unlimited integrations, the mobile SDK, a prebuilt auth widget, historic data retrieval and deduplication. There is no free tier, only a 30-day money-back guarantee, and no separate startup plan — [Terra pricing](https://tryterra.co/pricing)
- A signed BAA for HIPAA is listed only under Enterprise (custom price), along with dedicated servers and storage — [Terra pricing](https://tryterra.co/pricing)
- STALE/CONFLICT: a search-engine summary cited an older Terra "Quick Start starting at $99/month plus usage". The live page now says $399–$499/mo, so treat $99 as outdated — [Terra pricing](https://tryterra.co/pricing)

**ROOK (tryrook.io)**
- Core is $399/mo for up to 750 active users. Core+ is $999/mo for up to 5,000 users and includes 3 free add-ons. Business is $1,999/mo for up to 15,000 users with all add-ons and assisted onboarding. Enterprise is custom with unlimited users — [ROOK pricing](https://www.tryrook.io/pricing)
- No per-user rate is published: "billing adjusts based on usage beyond" the plan limit, with no amounts given. The standard contract is 12 months, cancellable with 30 days' notice. There is no free tier; a sandbox is available before production — [ROOK pricing](https://www.tryrook.io/pricing)
- Relevant add-ons (per month): Notification Webhook +$99, Granular Data +$249, Clinical Ready (FHIR R4) +$79, ROOK App +$499, Branded Auth +$249 ("On hold") — [ROOK pricing](https://www.tryrook.io/pricing)
- A BAA is available "when the customer is a Covered Entity or Business Associate". The pricing page mentions no GDPR or HIPAA certification — [ROOK pricing](https://www.tryrook.io/pricing)

**Junction (formerly Vital, tryvital.io → junction.com)**
- Launch (wearables) is $300/mo billed monthly, a flat fee for 1–500 connected users. It includes the Link widget, 300+ standard device integrations (premium and Bluetooth excluded), the sandbox and analytics. Listed as "HIPAA compliant, GDPR ready", but no BAA on Launch — [Junction pricing](https://www.junction.com/pricing)
- Enterprise is custom, billed annually, with unlimited users. It adds Premium and Bluetooth integrations, custom OAuth credentials, the Junction iOS app, a HIPAA BAA, SOC 2 Type 2, ISO 27001 and customer-managed keys — [Junction pricing](https://www.junction.com/pricing)
- There is no startup plan. FAQ: "Launch is the cheapest plan on the market at $300 a month." The sandbox and docs are free. EU data residency is not stated — [Junction pricing](https://www.junction.com/pricing)

**Thryve (thryve.health, Germany), prices in EUR**
- Free Trial: 25 users. Start Up: €499/mo for 500 users plus €0.50 per extra user, with a 14-day free trial. Scale Up: €1,000/mo for 5,000 users plus €999 per additional 10,000 users, a "special plan for startups… less than 10 years of founding". Enterprise: bespoke — [Thryve pricing](https://www.thryve.health/pricing)
- Start Up has no historical data fetching and only 2 weeks of data storage. Scale Up adds historical fetch up to 14 days, 1-month storage and custom OAuth credentials — [Thryve pricing](https://www.thryve.health/pricing)
- Compliance: "100% GDPR and HIPAA compliant", "All data processed and stored by Thryve is hosted in Germany", ISO 9001 & 27001 certified, and a DPA/BAA in all tiers — [Thryve pricing](https://www.thryve.health/pricing)

**Spike API (spikeapi.com)**
- Sandbox plan "Starts from $450/month". Enterprise is custom. Included users and per-user price are not published. The site claims 40+ providers and 500+ devices through a single SDK, and GDPR, HIPAA and CCPA compliance — [Spike pricing](https://spikeapi.com/pricing)
- A banner on the pricing page reads "Raintree Systems Acquires Spike Technologies" — [Spike pricing](https://spikeapi.com/pricing). A competitor page dates the acquisition to July 2026 (not independently verified) — [Open Wearables vs Spike](https://openwearables.io/compare/spike.md)

**Sahha (sahha.ai)**
- Starter: $299/mo billed annually or $399/mo monthly, 1,000 users included, then $0.40/user, 30-day data retention, GDPR DPA. Pro: $1,499/mo annually or $1,999/mo monthly, 10,000 users included, then $0.20/user, 120-day retention, BAA and DPA. Enterprise: custom. There is a 30-day free trial, and sandbox users are not counted. SOC 2 Type II on all plans — [Sahha pricing](https://sahha.ai/pricing/)
- The pricing page says "All 165 sources" and "Biomarkers 100+", but does not confirm weight or body-composition support — [Sahha pricing](https://sahha.ai/pricing/)

**Validic (validic.com)**
- No public price list. The pricing page says pricing scales with the patient population. Third parties describe a sales-led PMPM (per member per month) model plus platform fees, sold via AWS Marketplace private offers — [APIs.io Validic profile](https://apis.io/plans/validic/validic-plans-pricing/)
- ITQlick claims a $500/mo starting price (unverified third party) — [ITQlick](https://www.itqlick.com/validic-inform). Validic is positioned for RPM, health plans and providers rather than consumer fitness — [Validic health plans](https://validic.com/how-we-help/health-plans/)

**Open Wearables (openwearables.io, open source)**
- The core is MIT-licensed and self-hosted in your own cloud account and region, and data lands in your database. The software is free. You pay your own cloud bill "never marked up by us". A paid Enterprise license (SLA, all modules) and one-off deployment/integration services are optional, with prices not in the fetched page — [Open Wearables vs Spike](https://openwearables.io/compare/spike.md)
- Providers: direct cloud APIs for Garmin, Whoop, Oura, Polar, Suunto, Withings, Strava, Ultrahuman, SensorBio, Google Health API and Fitbit. On-device via mobile SDKs: Apple Health, Google Health Connect and Samsung Health. New sources are built on request "usually in two to three weeks" — [Open Wearables vs Spike](https://openwearables.io/compare/spike.md)

### Inferences
- For a small trainer app (<500 users), the cheapest published options are Junction Launch ($300), Sahha Starter ($299 annual) and ROOK Core / Terra annual ($399). Junction Launch excludes Bluetooth integrations, which matters for Omron BLE scales.
- Terra's per-authentication model means a user who connects both Withings and Apple Health costs 2 × 200 credits. Per-user plans (ROOK, Thryve, Sahha) are more predictable for multi-source users.
- Thryve's EU hosting (Germany) is the clearest data-residency statement among the vendors, which is relevant for GDPR-sensitive deployments.

### Gaps
- The Terra overage tier schedule, Spike volume pricing, Validic list prices and Open Wearables Enterprise prices are not published (contact sales).
- Junction's price above 500 users is Enterprise/custom, so there is no published number for 1,000+ users.

---

## 2. Supported scale brands / sources, and InBody

### Takeaway
Withings is supported almost everywhere, and Garmin, Fitbit (now via the "Google Health API") and Omron are common. Renpho and Eufy have no direct cloud integration at any aggregator I checked. They reach aggregators only indirectly, through Apple Health or Health Connect. Terra is the only aggregator with a documented direct InBody (LookinBody) integration, and it requires your own InBody API credentials.

### Cited Findings
- **Terra + InBody:** a dedicated InBody integration page. "You supply your own InBody app credentials", obtained by applying through InBody's web API programme. Terra polls InBody every 5–10 minutes per connected user and POSTs the normalized Body payload to your webhook. Historical data is available via start_date/end_date. Named data includes body fat, BMI and BMR. Devices listed: BP170, BPBIO220/250/320/750, BWA and "Inbody" ("7 InBody devices") — [Terra InBody integration](https://tryterra.co/integrations/inbody)
- CONFLICT: another version of Terra's InBody page claims "instant data delivery" (push). The fetched live page says polling — [Terra InBody (landing-cf)](https://landing-cf.tryterra.co/integrations/inbody) vs [Terra InBody](https://tryterra.co/integrations/inbody)
- **LookinBody Web API:** you apply via a form, InBody approves, you generate an API key, and requests are accepted only from whitelisted IPs. InBody has announced it is phasing out impedance values from exported results — [InBody LB Web API setup FAQ](https://lbwebfaq.inbodyusa.com/support/solutions/articles/69000848771-lb-web-integration-api-key-setup); [InBody integration update](https://inbodyusa.com/blogs/inbodyblog/lookinbody-integration-update/)
- **Junction providers:** cloud OAuth: Google Health API (`google_health`, Fitbit/Pixel Watch), Garmin, Withings ("scales, watches, health monitors"), Polar, Oura, WHOOP, Omron Cloud ("blood pressure monitors and scales") and others. Password auth: Beurer. SDK-based: Apple HealthKit, Health Connect, Samsung Health. Bluetooth: `omron_ble` (BP monitors and scales), Beurer BLE BP. Planned: Xiaomi. Google Fit is marked deprecated. Renpho, Eufy and InBody are not listed — [Junction providers](https://docs.junction.com/wearables/providers/introduction.md)
- **ROOK sources:** a press release claims 72 data sources and 500+ devices, including Apple Health, Health Connect, Garmin Connect, Oura, WHOOP, Polar, Withings and Samsung Health — [Fitt Insider / ROOK press release](https://insider.fitt.co/press-release/rook-evolves-beyond-wearables-to-become-the-infrastructure-for-the-continuous-health-record/). ROOK added a dedicated Samsung Health SDK — [ROOK changelog: Samsung Health SDK](https://rook.canny.io/changelog/samsung-health-sdk)
- **Terra:** the InBody page lists only Omron among the alternative "Body" sources — [Terra InBody integration](https://tryterra.co/integrations/inbody)
- **Thryve and Spike** both claim 500+ devices and sources — [Thryve search snippet](https://www.thryve.health/pricing); [Spike pricing](https://spikeapi.com/pricing)
- **Renpho:** user reports say the Renpho app syncs to Apple Health and Google Fit. This is a forum source, not official — [Quantified Self forum](https://forum.quantifiedself.com/t/body-fat-scale-with-public-api-withings-vs-fitbit-or-something-else/8402)

### Inferences
- For Renpho, Eufy, Xiaomi and other budget Bluetooth scales, the realistic route is the vendor app → Apple Health / Health Connect / Samsung Health → the aggregator's mobile SDK (or your own native code). This means only the fields those platforms model reach you (see section 4), typically weight, % fat, lean mass, BMI (iOS only), plus bone/water mass and BMR on Android.
- For InBody (common in gyms and trainer studios), Terra is the only off-the-shelf aggregator option found. You still need an InBody API approval, which is effectively the same as integrating LookinBody directly.

### Gaps
- No ROOK, Thryve, Spike, Sahha or Validic document confirmed InBody, Renpho or Eufy support. Full device lists are in Airtable embeds or behind portals that could not be fetched.
- Whether Garmin Index and Fitbit Aria body fat arrive via each aggregator's body endpoint was not confirmed per vendor (another researcher covers those vendor APIs).

---

## 3. Body-composition data model, user-connection model, webhooks, mobile SDKs, compliance, LatAm

### Takeaway
All major aggregators follow the same pattern. You create a user keyed by your own ID, open a hosted widget or link for cloud OAuth (the aggregator stores and refreshes tokens), receive webhooks, and must embed their mobile SDK in your own iOS/Android app for Apple Health, Health Connect and Samsung Health. Junction has the richest published body schema.

### Cited Findings
- **Junction body summary fields:** `weight` (kg), `fat` (% total body fat), `water_percentage`, `muscle_mass_percentage`, `bone_mass_percentage`, `visceral_fat_index`, `body_mass_index`, `lean_body_mass_kilogram`, `waist_circumference_centimeter`, `calendar_date`, plus a `source` object (`provider`, `type`, `app_id` for multi-source providers like Apple Health/Health Connect, `device_id`). The `user_id` is Junction's ID, which you store against your user. Requests use the `X-Vital-API-Key` header — [Junction body summary API](https://docs.junction.com/api-reference/data/body/get-summary.md)
- **Terra body fields** (FAQ): `weight_kg`, `height_cm`, `bodyfat_percentage`, `lean_mass_g`, `bone_mass_g` and BMR, "when the source provides them" — [Terra body measurements FAQ](https://docs.tryterra.co/faq/help-topics/data-api-sdk/data-model-fields-and-units/body-measurements-supported)
- **Terra connection flow:** `POST /widget/session` (replaces the deprecated generateWidgetSession) with a `reference_id` (your user ID). After login the widget redirects with `user_id` and `reference_id`, and Terra sends an `auth` webhook. On reauth Terra issues a new user_id and a `user_reauth` webhook with `old_user_id`. Reusing the same reference_id avoids duplicate users — [Terra widget docs](https://docs.tryterra.co/unified-api/user-authentication/implementation-terra-widget); [Terra reauth FAQ](https://docs.tryterra.co/faq/help-topics/no-data/auth-scopes-user-id-matching/reauth-webhook-user-id-changes)
- **Junction:** cloud OAuth uses Junction's default app, or "Bring Your Own OAuth" on higher plans. Apple HealthKit, Health Connect and Samsung Health are "SDK-based" sources, so they require the Junction mobile SDK in your app — [Junction providers](https://docs.junction.com/wearables/providers/introduction.md); custom OAuth credentials are an Enterprise feature — [Junction pricing](https://www.junction.com/pricing)
- **ROOK:** Body Summary is part of "pre-existing data". It covers the last 7 days for API sources and up to 29 days for SDK sources, and you activate it in "Customize ROOK". When several sources overlap, ROOK prioritises direct device sources over health kits/SDK extractions — [ROOK changelog: pre-existing data](https://rook.canny.io/changelog/pre-existing-data). ROOK offers React Native Health Connect and Capacitor SDKs — [npm react-native-rook-health-connect](https://www.npmjs.com/package/react-native-rook-health-connect); [ROOK Capacitor SDK](https://rook.canny.io/changelog/launching-of-our-capacitor-sdk). Webhook notifications are a paid add-on (+$99/mo) on Core — [ROOK pricing](https://www.tryrook.io/pricing)
- **Thryve:** historical fetch is not available on Start Up and only 14 days on Scale Up — [Thryve pricing](https://www.thryve.health/pricing)
- **Compliance summary (from pricing pages):**
  - Terra: BAA on Enterprise only — [Terra pricing](https://tryterra.co/pricing)
  - Junction: HIPAA/GDPR-ready on Launch, BAA, SOC 2 and ISO 27001 on Enterprise — [Junction pricing](https://www.junction.com/pricing)
  - Thryve: GDPR/HIPAA, Germany hosting, ISO 27001 — [Thryve pricing](https://www.thryve.health/pricing)
  - Sahha: SOC 2 Type II, BAA on Pro — [Sahha pricing](https://sahha.ai/pricing/)
  - Spike: GDPR/HIPAA/CCPA — [Spike pricing](https://spikeapi.com/pricing)
  - ROOK: BAA on eligibility — [ROOK pricing](https://www.tryrook.io/pricing)

### Inferences
- Regardless of aggregator, an iOS app with HealthKit entitlement and an Android app with Health Connect permissions are still needed for on-device sources. Aggregators remove cloud-OAuth/token/polling work and normalization, not the mobile-permission and app-store review work.
- Junction's schema exposes muscle mass, water, bone and visceral fat as fields. Those fields will be null for sources coming via HealthKit, which has no such types (see section 4).

### Gaps
- ROOK's body-summary field list, and its LatAm/Spanish-language support (docs, support, data residency in Mexico/LatAm), could not be confirmed from official pages this session. Nothing found states Spanish-language docs or LatAm hosting; ask ROOK sales.
- Junction's webhook and `client_user_id` details were not in the fetched page (they exist in other Junction docs, not verified here).

---

## 4. Apple HealthKit (iOS)

### Takeaway
HealthKit offers bodyMass, bodyMassIndex, bodyFatPercentage and leanBodyMass (plus height), with no muscle mass, water, bone or visceral-fat types. Access requires a native iOS app with the HealthKit entitlement. Background delivery is best-effort and capped in frequency, and App Store rules (5.1.3) bar using health data for advertising or storing it in iCloud.

### Cited Findings
- Body identifiers: `bodyMass`, `bodyFatPercentage` (scalar 0.0–1.0), `leanBodyMass` (mass) and `bodyMassIndex` are quantity sample types — [Apple: bodyFatPercentage](https://developer.apple.com/documentation/healthkit/hkquantitytypeidentifier/bodyfatpercentage.md); [Apple: leanBodyMass](https://developer.apple.com/documentation/healthkit/hkquantitytypeidentifier/leanbodymass.md); [Apple: bodyMassIndex](https://developer.apple.com/tutorials/data/documentation/healthkit/hkquantitytypeidentifier/bodymassindex.md); [HL7 FHIR value set of HealthKit types](https://build.fhir.org/ig/HL7/personal-health-record-format-ig/ValueSet-apple-health-kit-quantity-type-value-set.html)
- An Apple Developer Forums feature request asks Apple to add body-composition types (muscle, segmental etc.) that smart scales report, which shows they are not available today — [Apple forums thread 802918](https://developer.apple.com/forums/thread/802918)
- Background delivery: iOS 15+ requires the `com.apple.developer.healthkit.background-delivery` entitlement. The system wakes the app "at most once per time period" of the requested frequency, and "some sample types have a maximum frequency of hourly" (e.g., stepCount on iOS). Observer queries must be set up in `didFinishLaunchingWithOptions`. If the completion handler isn't called, HealthKit uses backoff, and after 3 failures it stops sending background updates. Not testable on the Simulator — [Apple: enableBackgroundDelivery](https://developer.apple.com/documentation/healthkit/hkhealthstore/enablebackgrounddelivery%28for:frequency:withcompletion:%29.md)
- App Review 5.1.3(i): health/fitness data (including HealthKit) may not be used or disclosed to third parties for advertising, marketing or data mining other than improving health management or health research. "You must disclose the specific health data that you are collecting." 5.1.3(ii): no false data written into HealthKit, and personal health information may not be stored in iCloud. 2.5.1: HealthKit should be used for health and fitness purposes and the integration indicated in the app description — [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)

### Inferences
- A web-only or PWA trainer app cannot read HealthKit. You need a native iOS app or a native wrapper (React Native/Flutter/Capacitor), either your own or the aggregator's SDK inside your app. Junction also offers a "Junction iOS app" on Enterprise — [Junction pricing](https://www.junction.com/pricing). That option could avoid shipping your own app; it is not verified how that app works.
- Because scale weigh-ins are infrequent, hourly-capped background delivery is acceptable. Syncing on app open plus a background observer is the typical design.

### Gaps
- The "Authorizing access to health data" page body did not load. Per-type read/write authorization, the fact that apps cannot tell if read access was denied, the `NSHealthShareUsageDescription` key, and data being unavailable while the device is locked are well-known HealthKit behaviours but are unverified in this session. Confirm on [Apple: Authorizing access to health data](https://developer.apple.com/documentation/healthkit/authorizing-access-to-health-data).
- Whether bodyMass is hourly-capped for background delivery was not confirmed. Apple only names stepCount as an example.

---

## 5. Google Health Connect (Android), Samsung Health SDK, Google Fit deprecation

### Takeaway
Health Connect offers Weight, BodyFat, LeanBodyMass, BoneMass, BodyWaterMass, BasalMetabolicRate and Height records, but no BMI, muscle-mass or visceral-fat record. Reads are limited to 30 days before first permission grant unless you get `READ_HEALTH_DATA_HISTORY`. Background reads need an extra permission, and Play requires a Health apps declaration. The Google Fit APIs are deprecated in 2026 and closed to new sign-ups since May 2024. Samsung's legacy Health SDK was deprecated on 31 Jul 2025.

### Cited Findings
- Body Measurement records and permissions:
  - BasalMetabolicRateRecord (`READ_BASAL_METABOLIC_RATE`)
  - BodyFatRecord (percentage, `READ_BODY_FAT`)
  - BodyWaterMassRecord (`READ_BODY_WATER_MASS`)
  - BoneMassRecord (`READ_BONE_MASS`)
  - HeightRecord (`READ_HEIGHT`)
  - LeanBodyMassRecord (`READ_LEAN_BODY_MASS`)
  - WeightRecord (`READ_WEIGHT`, aggregates WEIGHT_AVG/MAX/MIN)
  - The full data-type table contains no BMI, skeletal-muscle or visceral-fat record.
  - Source: [Android: Health Connect data types](https://developer.android.com/health-and-fitness/guides/health-connect/plan/data-types)
- Extra read permissions: `android.permission.health.READ_HEALTH_DATA_IN_BACKGROUND` and `android.permission.health.READ_HEALTH_DATA_HISTORY` — [Android: data types](https://developer.android.com/health-and-fitness/guides/health-connect/plan/data-types)
- "By default, all applications can read data from Health Connect for up to 30 days prior to when any permission was first granted". Without the history permission, reading older records errors. On Android 14+ there is no limit on reading your own app's data, and on Android 13 and lower there is a 30-day limit on all data. If the app is uninstalled, permissions (including history) are revoked and the 30-day window resets — [Android: Read data](https://developer.android.com/health-and-fitness/guides/health-connect/develop/read-data)
- Background reads use WorkManager after checking `FEATURE_READ_HEALTH_DATA_IN_BACKGROUND` availability. The default page size is 1,000 records, and rate limits apply — [Android: Read data](https://developer.android.com/health-and-fitness/guides/health-connect/develop/read-data)
- Play policy: since 31 Aug 2024, apps requesting Health Connect permissions complete the Health Connect questions in the Health apps declaration (Play Console → App content). You give the purpose, use case and justification per data type. Approved categories include fitness and wellness and fitness coaching. You must request only the data types you need, have a public privacy policy, and give prominent disclosure. Adding or removing types requires resubmission — [Google Play Health Connect policy FAQ](https://support.google.com/googleplay/android-developer/answer/12991134); [Android: declare access](https://developer.android.com/health-and-fitness/guides/health-connect/publish/declare-access?authuser=3)
- Google Fit:
  - "The Google Fit APIs, including the Google Fit REST API, will be deprecated in 2026", and "Developers cannot sign up to use these APIs as of May 1, 2024". After the migration period, the APIs "will no longer be available".
  - "There is no alternative to the Fit REST API". Google points to Health Connect (on-device) or the new **Google Health API** (cloud, account-centric).
  - Source: [Android: Fit APIs end of service FAQ](https://developer.android.com/health-and-fitness/guides/health-connect/migrate/fit-apis-end-of-service)
- STALE: the earlier announced turndown date of June 30, 2025 has been superseded by the "2026" wording — [9to5Google, May 2024](https://9to5google.com/2024/05/04/google-fit-api-shutdown/). Junction lists `google_fit` as deprecated and Google Health API (`google_health`) as the Fitbit/Pixel source — [Junction providers](https://docs.junction.com/wearables/providers/introduction.md)
- Samsung:
  - The legacy Samsung Health SDK for Android was deprecated 31 July 2025, replaced by the Samsung Health Data SDK. Reading works in developer mode without a partner request, but writing requires one — [Samsung Health Data SDK overview](https://developer.samsung.com/health/data/overview.html); [Samsung migration guide](https://developer.samsung.com/health/data/migration-guide/overview.html)
  - Samsung's overview lists body composition among write types rather than read types. Samsung's own blog shows reading Galaxy Watch BIA body composition (weight, height, body fat, BMR) via Health Connect instead — [Samsung blog: body composition via Health Connect](https://developer.samsung.com/health/blog/reading-body-composition-data-with-galaxy-watch-via-health-connect-api)
  - A non-official June 2026 guide says distribution to real users needs partner approval — [Nirmitee guide](https://nirmitee.io/blog/samsung-health-api-integration-guide/)

### Inferences
- For Android, Health Connect alone covers Samsung Health (it syncs there) and most scale apps, so a separate Samsung SDK integration is optional.
- Requesting `READ_HEALTH_DATA_HISTORY` is worth it for onboarding trainees with years of weigh-ins, but it adds justification work in the Play declaration.
- BMI must be computed server-side from weight/height on Android. Muscle mass, visceral fat and segmental data are lost on both on-device platforms, so cloud APIs (Withings, Garmin, InBody) are required for "full" composition.

### Gaps
- No exact 2026 shutdown day for Google Fit was published on the fetched page.
- Samsung Data SDK read support for body composition is ambiguous (official overview vs blog).

---

## 6. Build vs buy: cost estimate for 100 / 1,000 / 10,000 connected users

### Takeaway
At list prices, buying costs about $300–500/mo at 100 users, $500–1,000/mo at 1,000 users, and $1,500–10,000/mo at 10,000 users, depending on the vendor. Terra's credit model is the most expensive at scale for single-source users, and Sahha Pro, ROOK Business and Thryve Scale Up are the cheapest. Building in-house avoids per-user fees but carries engineering and maintenance costs. Open Wearables (MIT) is a middle path.

### Cited Findings (inputs)
- Terra: $499/mo (monthly) incl. 100k credits, 200 credits per active auth per month, $0.005/credit overage starting rate — [Terra pricing](https://tryterra.co/pricing)
- ROOK: Core $399 (≤750), Core+ $999 (≤5,000), Business $1,999 (≤15,000), webhook add-on $99 on Core — [ROOK pricing](https://www.tryrook.io/pricing)
- Junction: Launch $300 (≤500), Enterprise custom — [Junction pricing](https://www.junction.com/pricing)
- Thryve: Start Up €499 (500) + €0.50/extra user, Scale Up €1,000 (5,000) + €999/10,000 extra — [Thryve pricing](https://www.thryve.health/pricing)
- Sahha: Starter $299 annual/$399 monthly (1,000) + $0.40/user, Pro $1,499 annual/$1,999 monthly (10,000) + $0.20/user — [Sahha pricing](https://sahha.ai/pricing/)
- Spike: from $450/mo, volume not published — [Spike pricing](https://spikeapi.com/pricing)
- Open Wearables: free MIT core, self-hosted — [Open Wearables vs Spike](https://openwearables.io/compare/spike.md)

### Inferences (my calculations from list prices; assumes 1 data source per user and few events, which suits weekly weigh-ins)

| Vendor (list price) | 100 users | 1,000 users | 10,000 users |
|---|---|---|---|
| Terra (monthly billing) | $499 (20k credits ≤ 100k incl.) | ~$999 (200k credits → 100k overage × $0.005) | ≤ ~$9,999 (2M credits; actual lower because per-credit price drops at volume, tiers unpublished) |
| ROOK | $399 Core (+$99 webhook) | $999 Core+ | $1,999 Business |
| Junction | $300 Launch | Enterprise: contact sales | Enterprise: contact sales |
| Thryve (EUR) | €499 | €749 Start Up (or €1,000 Scale Up with history) | ~€1,999 Scale Up (€1,000 + €999 block) |
| Sahha (annual) | $299 | $299 | $1,499 Pro |
| Spike | ≥$450 | contact sales | contact sales |
| Validic | contact sales | contact sales | contact sales |
| Open Wearables | $0 licence + hosting + own engineering | same | same |

- Per user per month at 10,000 users: Sahha ~$0.15, ROOK ~$0.20, Thryve ~€0.20, Terra up to ~$1.00. Users with 2 sources double Terra's auth credits.
- Build-direct effort (inference, not sourced):
  - A native HealthKit module plus a Health Connect module (permissions UX, background sync, store review declarations) is needed in both build and buy scenarios, unless you use an aggregator's SDK, which still ships inside your app.
  - Each direct cloud integration (Withings, Garmin, Google Health API, InBody LookinBody) adds OAuth/partner approval, token refresh, webhooks/polling, normalization and ongoing API-change maintenance. Garmin and InBody require partner-program approval.
  - At 100–1,000 users, an aggregator fee of $300–1,000/mo is typically far below the cost of the engineering time. At 10,000 users, ROOK, Sahha and Thryve stay under ~$2k/mo, so the buy case remains strong unless per-unit margins are thin or data must stay fully in-house, where Open Wearables self-hosting fits.

### Gaps
- No vendor publishes Terra volume tiers or Junction/Spike/Validic volume pricing, so the 1,000 and 10,000 figures for those are list-price estimates or unknown.
- No credible published benchmark of engineer-weeks per direct integration was found. The effort statements above are reasoned estimates, not sourced figures.
