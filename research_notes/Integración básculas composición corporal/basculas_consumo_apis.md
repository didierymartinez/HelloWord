# Consumer smart body-composition scales: data access paths for a third-party fitness/PT app (late 2026)

Scope: consumer BIA scales as an alternative to InBody. The focus is how a third-party app gets each user's data: direct cloud API with per-user OAuth, Bluetooth SDK, or only through Apple HealthKit or Google Health Connect. Aggregators (Terra, Vital, Rook, Thryve, Sahha) are covered by another researcher and appear here only in passing.

Research date: 2026-12-08. Many sources are vendor pages or affiliate-style review sites. Quality is flagged below where it matters. Statements marked "(unverified)" come from background knowledge and found no source in this session. Treat them as leads, not facts.

---

## 1. Withings (Body+, Body Smart, Body Comp, Body Scan): Public API / Health Solutions

### Takeaway
Withings has the most complete direct option. Its Public API is self-serve, uses per-user OAuth 2.0, has webhooks and is free up to 100 users (more after a ~5-minute app review). Two caveats:
- **Membership requirement:** from **October 12, 2026**, Withings accounts created after that date need a paid **Withings+** membership to share data with a free-plan app. This also applies to the Apple Health and Google Health routes. Enterprise (custom pricing) removes it.
- **Metrics:** advanced metrics (segmental, visceral fat, ECW/ICW) may not all come through the API, or may be limited to certain plans.

### Cited Findings
**API model and access**
- The Public API is "designed for individuals and partners without a formal contract." — [Withings developer docs index](https://developer.withings.com/api-reference/)
- The Public API lets individuals and companies "whether or not they have a Withings contract" access data from Withings users who consented. — [Withings app-to-app solution](https://developer.withings.com/developer-guide/v3/withings-solutions/app-to-app-solution/) (search snippet)
- OAuth 2.0 lifetimes:
  - Authorization code: valid **30 seconds**.
  - Access token: **3 hours** (10,800 s).
  - Refresh token: **1 year**. After rotation, the old refresh token stops working 8 hours after a new one is issued. — [Withings llms.md API reference](https://developer.withings.com/llms.md)
- Webhooks:
  - Subscribe via the notify endpoint (`action=subscribe`, `action=list`).
  - Withings POSTs `userid`, `startdate`, `enddate`, `appli` to your callback URL, and you then fetch that range with `getmeas`.
  - `appli=1` is body metrics. Others: 4 sleep, 16 BP, 44 ECG, 46 activity, 54 AFib.
  - `appli` codes are a separate namespace from meastype codes. — [Withings llms.md](https://developer.withings.com/llms.md)
- Rate limits:
  - "Do not poll more than once every 10 minutes per user."
  - Error code 601 means rate limit exceeded. — [Withings llms.md](https://developer.withings.com/llms.md)
  - Plans page: Free tier has "standard rate limits"; Enterprise has "1,500+ requests/min". — [Withings API plans](https://static.withings.com/content/api/plans/plans.html)

**Scale meastype codes in `getmeas`** (official llms.md)

| Code | Measure |
|---|---|
| 1 | Weight (kg) |
| 5 | Fat-free mass (kg) |
| 6 | Fat ratio (%) |
| 8 | Fat mass (kg) |
| 76 | Muscle mass (kg) |
| 77 | Hydration (kg) |
| 88 | Bone mass (kg) |
| 91 | Pulse wave velocity (m/s) |
| 123 | VO2max |
| 140 | Vascular age |

Source: [Withings llms.md](https://developer.withings.com/llms.md)

- A third-party mirror of the Withings OpenAPI spec lists more types: **170 visceral fat**, **173 segmental fat-free mass**, **174 segmental fat mass**, **175 segmental muscle mass**. I could not confirm these on an official page. — [apis.io Withings measure API](https://apis.io/apis/withings/withings-measure-api/)
- Withings' "Available Health Data" page lists 18 scale biomarkers:
  - **Body composition:** Weight, Fat Mass, Fat Free Mass, Muscle Mass, Bone Mass, Water Mass, Fat Free Mass Segmental, Fat Mass Segmental, Muscle Mass Segmental, Intracellular Water (ICW), Extracellular Water (ECW).
  - **Cardio-vascular:** Standing HR, Pulse Wave Velocity (EU-only), Vascular Age, Visceral Fat, Basal Metabolic Rate.
  - **Nerve:** Nerve Response Score (US-only), Nerve Health Score (EU-only).
  - Device columns: Body, Body Pro, Body Smart, Body Comp, Body Pro 2, Body Scan, Body Scan 2, Body Fit.
  - The per-device checkmarks and plan requirements did not render, so I can't say which metrics need the Advanced Biomarkers plan. — [Withings Available Health Data](https://developer.withings.com/developer-guide/v3/data-api/all-available-health-data/)
- On a Withings community thread, a Withings support rep said Body Scan populated only weight/BMI types via `getmeas`. Users reported segmental and other metrics visible in the app but not in the API. The thread is undated and may be outdated. — [Withings support community](https://support.withings.com/hc/en-us/community/posts/11863145166097)

**Plans and cost** ([Withings API plans](https://static.withings.com/content/api/plans/plans.html))

| Plan | Price | Users | Includes |
|---|---|---|---|
| Start for Free | Free, self-serve | 100 (more after review) | Core biomarkers (Activity, Sleep, Body, Heart), REST, OAuth 2.0, webhooks, EU hosting/GDPR, community support |
| Enterprise | Custom, per active user | Unlimited | 1,500+ req/min, dedicated instances, US hosting with HIPAA, HDS certification, fleet management |
| Advanced Biomarkers | Custom, per active user and biomarker | Unlimited | Adds FDA/CE-cleared biomarkers (ECG, AFib, SpO2, vascular age, AHI), risk scores, AI-training contract |

- To go past 100 users on the free plan you need a Withings app review. It takes ~5 minutes and needs a client ID, a live app or demo link, and a privacy-policy URL. — [Withings API plans](https://static.withings.com/content/api/plans/plans.html)
- Source conflict on the free-tier cap:
  - The plans page says 100 users.
  - A search snippet of the developer guide said the default cap is 10 users, raised after review. — [developer guide API plans](https://developer.withings.com/developer-guide/v3/withings-solutions/withings-api-plans/)
  - The static plans page appears to be the current one.
- **Withings+ requirement (2026 change):**
  - "Starting October 12, 2026, Withings+ is required on Start for Free." Accounts created after that date need a membership to share health data with a free-plan app, including apps already live.
  - Accounts created earlier are unaffected.
  - If the membership lapses, sharing pauses but history is kept.
  - "Apple Health and Google Health routes are also subject to the requirement."
  - Enterprise and Advanced Biomarkers can remove the requirement. — [Withings API plans](https://static.withings.com/content/api/plans/plans.html)
  - A secondary source gives October 13, 2026. — [Terra blog](https://tryterra.co/blog/withings-apple-health-sync-subscription-new-accounts)
- Withings+ costs about **$9.95/month**, per a review site. — [smarthealthgadgets / review roundups](https://smarthealthgadgets.com/smart-scales)

**Hardware prices**
- Withings Body Smart: **99.95 EUR**. — [Withings Body Smart vs Garmin Index S2](https://www.withings.com/en-eu/pages/compare-body-smart-garmin-index)
- Best Buy US: Body Comp **$229.95**; Body Scan **$499.95**. Retail prices vary. — [Best Buy smart body scales](https://bestbuy.com/site/shop/smart-body-scale)
- One review roundup lists Body Comp at about $99. This conflicts with Best Buy and may reflect a sale or confusion with the Body Smart. — [smarthealthgadgets](https://smarthealthgadgets.com/smart-scales)
- Withings sells scales in Mexico (Spanish-language store with Body Smart and others). — [Withings MX scales](https://www.withings.com/mx/es/scales)

### Inferences
- For a Colombian PT app, the free tier (100 users, more after review) covers a pilot.
- At scale, the October 2026 Withings+ rule matters. New clients who create a Withings account after Oct 12, 2026 must pay roughly $10/month each, or the app must sign an Enterprise contract. The rule also applies to the HealthKit and Health Connect routes, so those don't avoid it.
- Basic composition (weight, fat %, fat mass, fat-free mass, muscle, water, bone) is reliably available through `getmeas`. Visceral fat, segmental and ECW/ICW should be tested in a sandbox before promising them to trainers.
- Per-user OAuth maps well to a coach/client model. Each client links their own Withings account, and a webhook triggers `getmeas`.

### Gaps
- **Multi-user (up to 8 users):** I found no source in this session on how a shared scale maps to accounts.
  - (Unverified) Withings Wi-Fi scales support up to 8 users. Each user has their own Withings account, and the scale assigns readings by weight profile. Unassigned or ambiguous readings must be claimed in the app.
  - Through the API, a reading appears under the account it is attributed to.
- Official per-device biomarker table, and which metrics are free-tier vs Advanced Biomarkers.
- Official US list prices for Body+, Body Smart, Body Comp and Body Scan in 2026, and whether Body+ is still sold.
- Colombian availability and price for Withings.

---

## 2. Garmin Index S2 / Index BPM: Garmin Connect Developer Program (Health API)

### Takeaway
- The Garmin Health API includes body composition summaries and is **free for approved business developers**. It is not self-serve, approval is selective, and developers report rejections without explanation.
- Tiers:
  - **Starter:** push only, no historical data.
  - **Enterprise:** push or ping/pull, 1+ month of history, unlimited users, custom terms.

### Cited Findings
- Access to the Garmin Connect Developer Program is free for approved business developers. The Health API is part of the program and lists Body Composition among its metrics. — [Garmin Developers, Health API](https://developer.garmin.com/gc-developer-program/health-api); [Program overview](https://developer.garmin.com/gc-developer-program/overview)
- Tier comparison (Garmin developer page as summarized by search):
  - Starter: "Delivery Push only … Historical Data Not included".
  - Enterprise: "Push or Ping/Pull … Historical Data 1 month +", unlimited users, technical support. — [Garmin enterprise Health API](https://developer.garmin.com/gc-developer-program/enterprise/health-api/)
  - A third-party guide says Enterprise terms are case by case. — [nirmitee Garmin guide](https://nirmitee.io/blog/garmin-api-integration-guide/)
- After approval you get an evaluation environment for testing. — [Garmin Program FAQ](https://developer.garmin.com/gc-developer-program/program-faq)
- A developer reported their access request (read-only body comp etc., with user consent) was rejected without notification. This is a single anecdote. — [Garmin forums](https://forums.garmin.com/developer/connect-iq/f/discussion/434542/garmin-connect-developer-program---access-request-rejected-without-notification)
- Ping/pull mechanics:
  - Ping is an HTTP POST telling you new data exists; you then call the REST API.
  - Garmin advises calling asynchronously after closing the ping connection.
  - The ping timeout is 30 seconds.
  - Push puts the data in the webhook body. — [Garmin Health API doc (Scribd copy)](https://www.scribd.com/document/794185184/Garmin-Connect-Developer-Program-Health-API); [openwearables guide](https://openwearables.io/blog/garmin-connect-api-developer-guide-activities-health-metrics.md)
- Body comp fields (secondary sources only):
  - Weight, BMI, body fat %, muscle mass, bone mass, body water, from Garmin Index scales.
  - The summary type is called `bodyComps`.
  - Garmin does not publish the official field schema outside the partner portal. — [openwearables guide](https://openwearables.io/blog/garmin-connect-api-developer-guide-activities-health-metrics.md); [open-wearables webhook docs](https://www.mintlify.com/yocxy2/open-wearables/api/webhooks/garmin)
- Index S2 retail at Best Buy US: $169.99 (sale, from $199.99) up to $223.99. Walmart: $199.99. — [Best Buy](https://www.bestbuy.com/product/garmin-usa-index-s2-smart-scale-white/JXF9YFTSVH); [Walmart](https://www.walmart.com/ip/896661321)
- Accuracy:
  - Live Science rates the Index S2 the most accurate scale it tested on weight (0.1 kg off a professional gym scale). — [Live Science](https://www.livescience.com/best-smart-scales)
  - A cited "MedGrade" review reports 8.2% average body-fat deviation vs DEXA, 11.5% in women. The original source was not verified. — [Live Science / roundup snippet](https://www.livescience.com/best-smart-scales)

### Inferences
- Garmin suits a business with a registered company and a clear privacy policy. Plan for the approval risk.
- Only users who already live in the Garmin ecosystem would buy an Index S2, so Garmin works as a secondary connector rather than the main scale recommendation.

### Gaps
- Official `bodyComps` field list.
- Whether body composition is in the Starter tier.
- Current OAuth version. (Unverified) Garmin historically used OAuth 1.0a and moved to OAuth 2.0 with PKCE around 2024-2025.
- Number of users per Index S2 scale. (Unverified) 16.
- Colombian pricing.

---

## 3. Fitbit Aria Air / Google: Fitbit Web API to Google Health API

### Takeaway
- **The Fitbit Web API is shut down.** End of support was **Sept 30, 2026**; turn-off was **Nov 2, 2026** (HTTP 410).
- Integrations must use the **Google Health API (v4)** with Google OAuth 2.0. All its scopes are **Restricted**, so a privacy and security review is required.
- The new API supports Weight and Body Fat.
- The Aria Air measures only weight, plus BMI derived from weight. It costs $49.95 and is weak for body-composition use.

### Cited Findings
- Fitbit Web API timeline:
  - "September 30, 2026: End of support": no bug fixes or support after that.
  - "November 2, 2026: API turn-off": Fitbit Web API and Fitbit OAuth endpoints return "410 Gone".
  - Some localized pages show slightly different dates. — [Google Health API: About](https://developers.google.com/health/about)
- Google Health API status:
  - `v4` is the stable, production-ready channel; `v4beta` is for testing only.
  - Fitbit authorization is replaced by Google OAuth 2.0.
  - "All Google Health API scopes are Restricted," which requires a privacy and security review.
  - Webhooks and intraday data are available for relevant types. — [Google Health API: About](https://developers.google.com/health/about)
- Data types:
  - `weight`, with value in `weightGrams`; scopes `.health_metrics_and_measurements.readonly` and `.writeonly`.
  - `body-fat`, a Sample type. The docs conflict on its scope: health_metrics vs activity_and_fitness.
  - No built-in BMI type.
  - Max query range of 90 days for most types.
  - Roadmap: BMR read/write in Q4 2026; more Health Connect types in Q4 2026 and Q1 2027. — [Google Health API data types](https://developers.google.com/health/data-types); [About](https://developers.google.com/health/about)
- Aria Air:
  - Still listed on Google Store at **$49.95**, syncing weight to the Google Health app. — [Google Store Aria Air](https://store.google.com:443/us/product/fitbit_aria_air?hl=en-US)
  - Google is ending new pairing and re-pairing for the older Aria and Aria 2 from **Nov 28, 2026**. — [Android Authority](https://androidauthority.com/google-fitbit-aria-scales-pairing-support-3738146)
- One source says the Google Health app gained two-way Apple Health sync in August 2026. This is a secondary, affiliate-style source. — [search roundup](https://www.wareable.com/health-tech/best-smart-scales-for-apple-health)

### Inferences
- The Fitbit or Google path is useful only to read weight and body fat that other scales (Renpho, Eufy and others) have written into a user's Google account.
- Restricted-scope verification, likely including a third-party security assessment, is a significant cost and time burden for a small app. Reading on-device via Health Connect is cheaper.

### Gaps
- Exact cost and duration of the Restricted-scope security assessment for the Google Health API.
- Whether third-party scale data written to Health Connect appears in the Google Health API cloud stream.
- Aria Air availability in Latin America.

---

## 4. Renpho, Eufy, Xiaomi, Wyze, Etekcity/VeSync, Omron, Huawei, Arboleaf, Lepulse, Hume, Qardio

### Takeaway
None of these brands offers a documented public per-user cloud API. Practical paths:
- **On-device HealthKit or Health Connect** reads, from the user's phone through your mobile app.
- **Paid aggregators** (Terra or Vital have Renpho connectors).
- **Reverse-engineered or unofficial clients**, which are fragile.
- **Direct BLE**, using either the standard Bluetooth SIG Weight Scale/Body Composition services or OEM module SDKs (Lefu/PPScale, QN/Yolanda) that are licensed commercially.

Sync is often limited to the **main or master user**.

### Cited Findings
**Renpho**
- No official public API documentation. — [apis.io Renpho](https://apis.io/providers/renpho/)
- An unofficial reverse-engineered Python client exists. — [PyPI renpho-api](https://pypi.org/project/renpho-api/); [blog on reverse-engineering](https://antoinebou12.github.io/CV/blog/posts/renpho-health-api-blueprint/)
- The Home Assistant integration reportedly broke with the current app. — [hass-renpho](https://github.com/neilzilla/hass-renpho)
- The Renpho Health app connects to Apple Health, Health Connect and Google Health. The Google Health link replaced the old Fitbit link (affiliate blog). — [selfmadenewbie](https://selfmadenewbie.com/renpho-not-syncing/)
- Renpho writes to Apple Health and Health Connect. — [Sahha Renpho page](https://sahha.ai/integrations/in/renpho)
- Aggregators Terra and Vital offer Renpho connectors. — [Terra](https://tryterra.co/integrations/renpho); [Vital](https://tryvital.io/wearables-api/renpho)
- About **$39** budget pick; one tester reports ~±3% body-fat variance. — [review roundups](https://www.garagegymreviews.com/best-smart-scales)

**Eufy (Anker)**
- The EufyLife app syncs to Apple Health, Google Fit, Fitbit and Health Connect (Health Connect needs Android authorization). The P3 is among the supported models. — [Eufy support](https://service.eufy.com/article-description/What-to-do-if-the-EufyLife-App-doesn-t-sync-with-the-Apple-Health-Fitbit-Google-Fit); [Eufy NZ FAQ](https://support.nz.eufy.com/support/solutions/articles/154000242614-is-it-possible-to-sync-data-with-other-apps-like-apple-health-google-fit-fitbit-etc-)
- **Only main-user data syncs.** — [Eufy NZ FAQ](https://support.nz.eufy.com/support/solutions/articles/154000242614-is-it-possible-to-sync-data-with-other-apps-like-apple-health-google-fit-fitbit-etc-)
- Fields synced to Apple Health: body fat %, BMI, height, lean body mass, weight. — [EufyLife App Store](https://apps.apple.com/us/app/eufylife/id1153481724)
- Live Science notes the P3 has limited third-party app support. — [Live Science](https://www.livescience.com/best-smart-scales)

**Xiaomi (S400 / Mi Body Composition Scale 2)**
- S400 data syncs to Apple Health **only for the master account**. Fields: weight, body fat rate, height, body fat index. Requires the Mi Home/Xiaomi Home Health permission. — [Xiaomi FAQ KA-235575](https://www.mi.com/global/support/faq/details/KA-235575/)
- Engadget calls the Xiaomi app weak. — [Engadget 2026](https://www.engadget.com/home/smart-home/best-smart-scale-160033523.html)
- Colombia: S400 at **COP 109,990** on Falabella, and about COP 95,000-99,900 on Mercado Libre. Generic BIA Bluetooth scales sell for about COP 28,000-30,000. Xiaomi sells the S200 and S400 via mi.com/co. — [Falabella CO](https://www.falabella.com.co/falabella-co/product/136725733/Xiaomi-Body-Composition-Scale-S400-Bascula-Smart-Digital-Bt/136725735); [Mercado Libre CO](https://listado.mercadolibre.com.co/bascula); [mi.com/co S200](https://www.mi.com/co/product/xiaomi-smart-scale-s200/)

**Wyze**
- Wyze Scale X lists Apple Health, Google Health and Health Connect as supported. — [Wyze Scale X](https://www.wyze.com/products/wyze-scale-x)

**Etekcity / VeSync**
- VeSync syncs to Apple Health, Google Fit and Fitbit (review site); Health Connect is also listed. — [Wareable](https://www.wareable.com/health-tech/best-smart-scales-for-apple-health); [alibaba insights](https://www.alibaba.com/product-insights/how-to-pick-a-smart-home-scale-that-syncs-seamlessly-with-both-google-fit-and-apple-health.html)

**Hume Body Pod**
- About **$229**, with an optional Hume Plus subscription at $9.99/month.
- Syncs to Apple Health; no public developer API found. — [Wareable Hume review](https://www.wareable.com/health-tech/hume-health-body-pod-review)

**Qardio (QardioBase)**
- Syncs to Apple Health (older sources). Its current status is unconfirmed. — [9to5mac 2016](https://9to5mac.com/2016/12/07/review-qardioarm-qardiobase-health/)

**BLE standards**
- Bluetooth SIG **Weight Scale Service (0x181D)** v1.0.1 and **Body Composition Service (0x181B)**.
- In the Weight Scale Profile, WSS is mandatory and BCS, User Data Service and Current Time Service are optional. — [Bluetooth SIG WSS](https://bluetooth.com/de/specifications/specs/weight-scale-service-1-0-1); [BCS](https://www.bluetooth.com/specifications/specs/body-composition-service-bcs/); [WSP spec](https://files.bluetooth.com/download/wsp-1-0-1)
- openScale (open-source Android app) uses 0x181B / Weight Measurement 0x2A9C as the template for new handlers. Its wiki lists supported scales by handler (BLE GATT vs advertisement broadcast). — [openScale: how to support a new scale](https://github.com/oliexdev/openScale/wiki/How-to-support-a-new-scale); [Supported scales](https://github.com/oliexdev/openScale/wiki/Supported-scales-in-openScale)

**OEM module SDKs**
- **QN/Yolanda:** scales use "a private protocol" that cannot be used directly through the phone's Bluetooth. You need their QNBleApi SDK. For bracelets, the SDK is "not completely open… contact our company for business negotiation." — [Yolanda FAQ](https://yolandaqingniu.github.io/en/attouched_list/faq.html)
- **Lefu (PPScale):** PPBluetoothKit handles scan, connect and parse; PPCalculateKit provides 4-electrode AC/DC and 8-electrode body-fat algorithms. No license terms were found. — [Lefu/Xinzhiyun Feishu doc](https://xinzhiyun.feishu.cn/docx/FZYwd286NouHxoxXVpccUCZ9n4c)
- **Elink (AILink SDK):** a public demo exists on GitHub. — [elinkthings](https://github.com/elinkthings/AILinkSDKDemoAndroid)
- Gadgetbridge supports some Lefu-based generic scales without the vendor app. — [Gadgetbridge Lefu](https://gadgetbridge.org/gadgets/scales/lefu/)

### Inferences
- For budget scales common in Colombia (Xiaomi, Renpho, generic Lefu or QN modules), the realistic integration is HealthKit or Health Connect inside the PT app.
  - These routes usually carry only weight, body fat % and lean mass/BMI.
  - Muscle mass, visceral fat, water and bone mostly stay inside the OEM app.
  - Only the master or main user is synced.
- Direct BLE via the standard 0x181B/0x181D profiles works only with scales that implement them. Most cheap Chinese scales use proprietary protocols or broadcast formats. Supporting them means a licensed OEM SDK (a commercial negotiation) or per-model reverse engineering.
- An app could still sell or recommend one "blessed" OEM-SDK scale (white-label from Lefu or QN) to its clients. That gives full metrics and offline BLE capture without cloud APIs, but the app then owns the body-composition algorithm and the support burden.

### Gaps
- No sources found this session for Omron, Huawei (Huawei Health Kit), Arboleaf, Lepulse or Zepp/Mi Fitness to Health Connect.
  - (Unverified) Huawei has Health Kit for developers, but its scope varies by region.
  - (Unverified) The Zepp Life / Mi Fitness apps sync to Health Connect.
- License terms and pricing for the Lefu, QN/Yolanda and Chipsea SDKs.
- Which retail brands implement the standard BCS.

---

## 5. Prices and Latin America availability (summary)

### Takeaway
Approximate 2025-2026 retail prices, by tier:

| Tier | Models | Approx. price |
|---|---|---|
| Budget | Xiaomi S400 | ~$25-30 (COP ~100-110k) |
| Budget | Renpho | ~$39 |
| Budget | Fitbit Aria Air (weight only) | $49.95 |
| Mid | Withings Body Smart | ~€100 |
| Mid | Garmin Index S2 | $170-224 |
| Mid | Hume Body Pod | ~$229 |
| Upper | Withings Body Comp | ~$230 |
| Upper | Withings Body Scan | ~$500 |

In Colombia, Xiaomi is the easiest to buy (mi.com/co, Falabella, Mercado Libre). Withings sells in Mexico, but no Colombian price was found.

### Cited Findings
- See the per-brand citations above. Xiaomi CO: [Falabella](https://www.falabella.com.co/falabella-co/product/136725733/Xiaomi-Body-Composition-Scale-S400-Bascula-Smart-Digital-Bt/136725735). Withings MX: [Withings MX](https://www.withings.com/mx/es/scales).

### Inferences
- The COP to USD conversion (~COP 4,000 per USD) is my approximation, not sourced.

### Gaps
- Official Colombian distribution for Withings, Garmin Index S2, Renpho and Eufy. Imports via Amazon or Mercado Libre are likely, but I did not verify this.

---

## 6. Accuracy vs InBody/DEXA (brief)

### Takeaway
Consumer foot-to-foot BIA scales are good for **trends** but have several-percentage-point error in absolute body fat versus DEXA. Errors are larger in women and lean athletes. Weight accuracy is excellent. Multi-frequency 8-electrode devices (InBody, Withings Body Scan handles) are closer to reference methods.

### Cited Findings
- Tester-reported body-fat variance:
  - Garmin Index S2 within ±2%.
  - Eufy P2 Pro ±2.5%.
  - Renpho ±3%. — [review roundup](https://www.garagegymreviews.com/best-smart-scales)
- Garmin Index S2: 8.2% mean deviation vs DEXA, 11.5% in women (MedGrade review cited by roundups); the manufacturer claims ±2.3%. — [Live Science](https://www.livescience.com/best-smart-scales)
- Live Science found a Withings Body scale showed "wildly different readings" vs professional gym body-composition scales. — [Live Science](https://www.livescience.com/best-smart-scales)
- Reviewers say smart scales are best for trends rather than absolute values. — [review roundups](https://www.smarterranking.com/fitness/best-smart-scales-2026/)

### Inferences
- A PT app should present scale-derived body fat as a trend and avoid comparing it directly with InBody readings from a gym.

### Gaps
- No peer-reviewed validation studies were retrieved this session. The figures above come from review sites, and some, like "MedGrade", are of unclear provenance.
