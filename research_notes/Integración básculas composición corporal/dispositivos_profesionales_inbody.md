# Analizadores profesionales de composición corporal (BIA) e integración con una app de entrenamiento: InBody como referencia

Research date: 2026-12-08. Most sources are vendor pages and support/FAQ articles found in late 2026. Many of them carry no date, so prices especially may be old. Where a price is not published, it is marked "price on request". Nothing below is a guess.

## 1. InBody: what integration routes exist, what the API exposes, how it is authenticated, and how users are identified

### Takeaway
For a third-party app, the main InBody route is the **LookinBody Web (LB Web) cloud API**:
- It is a facility-level, server-to-server REST service at apiusa.lookinbody.com.
- It uses an API key plus webhooks.
- It requires a paid LB Web subscription and approval from InBody.
- Members are matched across systems by **mobile phone number**, at least in the Trainerize integration. It is not per-user OAuth.

Local routes also exist for on-premise or offline setups: Open Protocol (serial/USB/LAN/Wi-Fi with HL7), the LookinBody120 Windows software (CSV/image export, HL7, GDT, local Web API), and LBS (Windows Message integration). InBody also offers custom builds through LookinBody Co.

### Cited Findings
**Overview of routes (InBody official "Data Integration" page, AU/TR regional sites)**
- All InBody products can send data to the **InBody Cloud Server**. InBody says that getting data from the cloud server "minimizes the development work" — [InBody AU – Data Integration](https://au.inbody.com/data-integration/)
- The cloud **Web API** covers professional InBody devices, blood pressure monitors and stadiometers, server to server. There are "two different API (OTP API, Subscription API) according to price", and the choice also depends on the cloud storage period and use of the InBody App. The page does not explain how the two tiers differ — [InBody AU – Data Integration](https://au.inbody.com/data-integration/)
- Direct (local) routes for professional InBody devices need a PC next to the device:
  - **Open Protocol**: your own software connects over Serial, USB, LAN or Wi-Fi. It supports HL7.
  - **LB120 (LookinBody120)**: Windows software that saves a CSV file or a result-sheet image to a folder. It also offers a Web API over the local network and supports HL7 and GDT.
  - **LBS**: Windows software that communicates through Windows Messages. Integrations can be written in C#, Java or Python.
  - **Data Solution**: LookinBody Co., Ltd. builds a custom solution.
  - [InBody AU – Data Integration](https://au.inbody.com/data-integration/); same content at [InBody TR](https://tr.inbody.com/?p=12541)
- Integration enquiries go through a form, with an email reply "within a week" — [InBody AU – Data Integration](https://au.inbody.com/data-integration/)

**LookinBody Web API (US)**
- InBody USA: "The majority of our partners have chosen to integrate with us via our Web API". Some partners are being onboarded to a **Connected Apps Marketplace** inside the LB Web portal. EHR/EMR integrations go through middleware and need extra scoping — [LB Web FAQ – Integration related guidance](https://lbwebfaq.inbodyusa.com/support/solutions/articles/69000873956-integration-related-guidance)
- Contacts: Integration@inbody.com for general integration questions, LBsupport@inbody.com for EHR/EMR, phone 323-932-6503 ext. 2 — [LB Web FAQ – Integration related guidance](https://lbwebfaq.inbodyusa.com/support/solutions/articles/69000873956-integration-related-guidance)
- Onboarding steps:
  1. Have an LB Web account with a connected device.
  2. Submit the API application form at inbodyusa.com/api-application-af/.
  3. After approval, log in to **https://apiusa.lookinbody.com**, go to SETUP and click "Get a New Key".
  4. Configure the **webhook** details from your developer and your developer's **server IP**, then click "Send Test".
  - The API is "a paid service and requires an active subscription". Trial accounts must pay first.
  - [LB Web FAQ – API key setup](https://lbwebfaq.inbodyusa.com/support/solutions/articles/69000848771-lb-web-integration-api-key-setup)
- The **LB Web API Terms of Use (v4, last updated 11/09/2023)** define two programs:
  - A "**Self-Serve API Program**", available right after registering for an API key on the Developer Site.
  - "**Vetted API Program(s)**", only for eligible developers who also sign a **Business Partner Agreement**.
  - [InBody LB Web API Terms of Use v4 (PDF)](https://inbodyusa.com/static/assets/files/LB%20Web%20API%20-%20Terms%20of%20Use%20(v4).pdf)
- Self-serve eligibility in the Terms: the app must help InBody-registered members use and understand their data, or must not make **more than 500 daily calls to each individual API endpoint**. Developers sign in to apiusa.lookinbody.com **with their LookinBody Web account username and password** to get credentials ("security keys, secrets, tokens"). Developers must **not require end users to get their own access credentials**, which confirms the model is facility/account-level — [Terms v4](https://inbodyusa.com/static/assets/files/LB%20Web%20API%20-%20Terms%20of%20Use%20(v4).pdf)
- Up to **100 test profiles** are allowed, and they must be created by hand — [Terms v4](https://inbodyusa.com/static/assets/files/LB%20Web%20API%20-%20Terms%20of%20Use%20(v4).pdf)
- Data and consent rules in the Terms:
  - The developer must get legally valid member **consent** before storing Profile Data. The consent must state how the data is used, when it is collected, and how to withdraw.
  - Profile Data may be **refreshed "only when the Member is actually using your Application and not on an automated schedule"**.
  - Content, "including the **User ID and the User Token**", must be deleted on member request or when the account closes.
  - Data acquired at the facility is "in your custody and control".
  - Selling data to brokers or ad networks is prohibited.
  - InBody may change fees, and the developer may then stop using the API.
  - [Terms v4](https://inbodyusa.com/static/assets/files/LB%20Web%20API%20-%20Terms%20of%20Use%20(v4).pdf)
- Named partners with LB Web integration guides: Trainerize, Smartabase/Teamworks AMS, Prospyr (requires IP whitelisting), PNOĒ, BodySite, Heads Up Health, OptiMantra, dotFIT, ClubReady, FitProTracker — [LB Web FAQ – LB Web API folder](https://lbwebfaq.inbodyusa.com/support/solutions/folders/69000564938); [Trainerize guide](https://lbwebfaq.inbodyusa.com/support/solutions/articles/69000833516-inbody-trainerize-integration); [OptiMantra guide](https://lbwebfaq.inbodyusa.com/support/solutions/articles/69000876818-lb-web-integration-optimantra-setup)
- There is a "3rd party integration guide request template" for partners asking InBody to publish a guide — [LB Web FAQ](https://lbwebfaq.inbodyusa.com/support/solutions/articles/69000810921-3rd-party-integration-guide-request-template)

**How users are identified on a shared device (Trainerize example)**
- Requirements: a paid LB Web subscription, an LB Web-compatible professional InBody, a Trainerize account with the API enabled, and signed legal documents.
- Setup: in LB Web, open Setup → Integration → "01. Connected Apps", accept the API terms, wait 24–48 h for review, then enter the Trainerize Group ID and API Key.
- **Matching is by mobile number**: the LB Web member profile and the Trainerize client profile must have the same Mobile #.
- Account Sync and Individual Sync create LB Web profiles for Trainerize members.
- **Historical results cannot be synced**. Results are only sent after the profile is synced.
- "Missing Result" does not resend results if a member typed the wrong profile information.
- [LB Web FAQ – Trainerize](https://lbwebfaq.inbodyusa.com/support/solutions/articles/69000833516-inbody-trainerize-integration)

**Consumer route (InBody app and home devices)**
- The InBody app (iOS) says it syncs steps and body composition data to **Apple Health**. App Store reviews are mixed: some users report the sync not working, or the H30 not connecting at launch — [App Store – InBody](https://apps.apple.com/us/app/inbody/id884923678)
- Only a third-party review says InBody supports **Health Connect, Apple Health and Samsung Health**. I found no official InBody confirmation of Health Connect — [Wareable – InBody vs Withings](https://www.wareable.com/health-tech/inbody-vs-withings)
- The free LB Web "Basic" tier includes **InBody App sync**: results are sent to the member's InBody App. It excludes the management portal, dashboards, member management and **API Integration** — [InBody USA – LookinBody Web](https://inbodyusa.com/products/lookinbody-web/)
- A web search summary of regional InBody pages mentioned an **OAuth consent route for home-use devices**. I could not confirm it on the page I fetched (the AU Data Integration page does not mention OAuth). The API Terms do refer to a "User ID and User Token" per member, which hints at a per-member token mechanism in some flows — [Terms v4](https://inbodyusa.com/static/assets/files/LB%20Web%20API%20-%20Terms%20of%20Use%20(v4).pdf)

### Inferences
- For a third-party app (for example in Colombia), the realistic path is:
  1. The gym or clinic owns the device and pays for LB Web.
  2. The app developer applies for API access (self-serve, or vetted with a Business Partner Agreement).
  3. The facility enters the app's credentials and webhook in LB Web.
  4. Results are pushed by webhook and matched to app users by phone number. A member ID may also be possible, but I did not confirm it.
  This is a **B2B, facility-level** integration, not "user logs in with InBody".
- The "refresh only when the member is actively using the app, not on a schedule" rule suggests webhook (push) delivery is the intended pattern, not polling.
- Phone-number matching depends on the member typing their number correctly at the device. A typo means the result is not delivered and cannot be recovered through "Missing Result". The app's UX should cover this, for example by showing the user the phone number to use.
- The LB Web API is US-hosted (apiusa). Other regions (EU/AU/LatAm) seem to use region-specific servers and distributors, so a Colombian gym's device may be registered in a different regional LB Web instance.
- The offline fallback is LB120 CSV/HL7 export plus a local agent that uploads to the app. This needs no InBody API approval but adds on-site software.

### Gaps
- I found no public **endpoint reference or field list** (JSON schema) for the LB Web API. The Developer Documentation seems to be available only after approval.
- How the device identifies a user at measurement time (typed ID vs phone number; InBody devices usually take an "ID" entry) was not confirmed by a fetched source. Only phone matching (Trainerize) is confirmed.
- Exact **API fees** are not published: "paid service", OTP vs Subscription tiers. Price on request.
- I could not confirm official OAuth/per-user consent flows for home devices, or Google Health Connect support.

## 2. InBody pricing: hardware, LookinBody Web, API (plus Colombia/LatAm)

### Takeaway
New professional InBody units cost roughly **US$9k–34k** list price in the US. LB Web is **US$30/month per device** (Standard). The API is an extra paid service with no public price. I found no Colombian price or distributor.

### Cited Findings
**InBody USA official shop list prices (fetched Dec 2026, undated)**

| Model | List price (USD) |
|---|---|
| InBody 270S | $9,055 |
| InBody 380 | $12,055 |
| InBody 580 | $18,315 |
| InBody 770 | $24,905 |
| InBody 970S | $33,805 |
| BWA 2.0 | $28,605 |

Source: [shop.inbodyusa.com – Body Composition Analyzers](https://shop.inbodyusa.com/collections/body-composition-analyzers)

**Other models and listings**
- **InBody 570**: $11,265 new (MDMaxx dealer); refurbished $8,680 (Recovery for Athletes); pre-owned about $5,850 on eBay. An undated older sales deck says $10,290 retail. The 570 appears to be replaced by the 580 in the current US shop — [MDMaxx](https://mdmaxx.com/products/inbody-ib570-570-body-composition-analyzer); [Recovery for Athletes](https://www.recoveryforathletes.com/products/inbody-570-body-composition-analyzer-refurbished); [Slideshare](https://www.slideshare.net/slideshow/inbody-value-proposition/83810211)
- **InBody 570 rental/lease**: from about $248.69/month — [KWIPPED](https://kwipped.com/rentals/product/inbody-570-body-composition-analyzer/28927)
- **InBody 270**: refurbished $5,498.50 in the US; €6,990 new in Greece — [Recovery for Athletes](https://www.recoveryforathletes.com/products/inbody-270-body-composition-analyzer-refurbished); [Digas (GR)](https://www.digas.gr/en-gb/body-composition-analyzer-inbody-270)
- **InBody 370S**: no current price found. Price on request.
- **Home devices**:
  - **H20N** at $299 (Walmart) — [Walmart – InBody](https://www.walmart.com/c/brand/inbody)
  - **InBody Dial H30** at $379 (Walmart; Wareable) — [Walmart](https://www.walmart.com/c/brand/inbody); [Wareable](https://www.wareable.com/health-tech/inbody-vs-withings)
  - InBody also sells the H20N in its own shop — [shop.inbodyusa.com H20](https://shop.inbodyusa.com/collections/h30-h20/products/h20)

**LookinBody Web subscription**
- **Standard: $30/month**. Includes 1 device connection, 1 admin login and up to 2 staff logins.
- Extra device: **$30/month**. Extra staff login: **$5/month**.
- Corporate/multi-location: standard rates **plus extra charges and setup fees** (on request).
- **60-day free trial** of the Standard plan, no card needed.
- [LB Web FAQ – Trial information](https://lbwebfaq.inbodyusa.com/support/solutions/articles/69000645644-trial-information)
- Annual billing is charged as 10 months (per the search snippet of the LookinBody gitbook; I did not fetch the page) — [LookinBody guide – payment](https://lookinbody.gitbook.io/guide/mx/account-management/payment)
- Plans shown on the product page: Basic (Free, app sync only), Standard, Franchise, Monthly, Yearly — [InBody USA – LookinBody Web](https://inbodyusa.com/products/lookinbody-web/)

**API cost**
- US: "a paid service", with an active subscription required — [LB Web FAQ – API key setup](https://lbwebfaq.inbodyusa.com/support/solutions/articles/69000848771-lb-web-integration-api-key-setup)
- Outside the US: OTP vs Subscription API "according to price" — [InBody AU](https://au.inbody.com/data-integration/)
- No numbers published. **Price on request.**

**Colombia/LatAm**
- No Colombian distributor or COP price was found in searches.
- A Spanish-language LookinBody guide path exists (gitbook "/mx/" for Mexico), which suggests LatAm LB Web localization — [LookinBody guide MX](https://lookinbody.gitbook.io/guide/mx/account-management/payment)

### Inferences
- Total cost of ownership for one gym, US list prices: device about $9k (270S) to $18k (580), plus $360/year LB Web, plus the API fee (unknown). LatAm prices are likely higher because of import duties and distributor margins. This is unverified.
- The app developer probably does not pay per device. The facility pays LB Web, and the developer or partner may pay the API fee. Who pays the API fee in practice is not documented.

### Gaps
- Official Colombia/LatAm pricing and the authorized distributor: not found. Contact InBody Latin America or the regional office.
- Current prices for the 370S, 570 (discontinued?) and the Dial H30 wall unit: not confirmed.
- API fee amounts, and the difference between the OTP and Subscription tiers.

## 3. Comparable professional devices: Tanita, Seca, Evolt 360, Styku/Fit3D, others

### Takeaway
- **Tanita** and **Seca** follow a clinical, PC-software model: TANITA PRO / seca analytics 115, with CSV/HL7/GDT/XML export. Tanita also offers an API.
- **Evolt 360** and **Styku** are cloud/subscription platforms with vendor APIs.
- Public prices are rare outside Tanita bundles and Styku plans.

### Cited Findings
**Tanita (MC-780, MC-980)**
- TANITA PRO software "store[s], track[s] and export[s] an unlimited number of client records" — [Tanita US – TANITA PRO](https://tanita.com/products/tanita-pro-software)
- The UK page lists export/interface options **CSV, HL7, GDT, API, Thedex**, with MC-780 and MC-980 compatible — [Tanita UK – TANITA PRO](https://tanita.co.uk/tanita-pro-software)
- **Windows only** — [Tanita EU – TANITA PRO](https://tanita.eu/tanita-pro-software)
- The MC-780 connects to TANITA PRO through a separately sold **Bluetooth kit** — [Tanita EU – MC-780MA P bundle](https://tanita.eu/mc780ma-p-grey-bundle-offer)
- TANITA PRO replaces the older **GMON** software, which Tanita calls "outdated & no maintenance" — [TANITA PRO spec sheet (PDF)](https://media2.lojer.com/storage/files/47/PDFs-Webshops/69/TANITAEN-PRO-Software-Spec-SheetDIGITAL.pdf)
- Prices:
  - TANITA PRO software €955.90, or €790 in an MC-780MA P bundle — [Tanita EU bundle](https://tanita.eu/mc780ma-p-grey-bundle-offer)
  - US: MC-780U PLUS P about $7,399.99, or $8,049.99 with printer and TANITA PRO (search-snippet figures from tanita.com, not individually fetched) — [Tanita US – analyzers](https://tanita.com/collections/body-composition-analyzers)
- Tanita also has a consumer "App Universe" and a Healthware product — [Tanita UK App Universe](https://tanita.co.uk/tanita-app-universe); [Tanita Healthware](https://tanita.com/products/tanita-healthware)

**Seca mBCA (mBCA 555 / 554 Ultra) + seca analytics 115**
- seca analytics 115 sends data to an EMR as **CSV, GDT, HL7 or XML**. Licenses come in 3 or 6 workstations — [seca analytics 115](https://www.seca.com/en_us/products/all-products/product-details/seca115.html)
- seca offers an **integration service** (HL7, GDT, custom interfaces), validated for acceptance — [seca Integration Service](https://www.seca.com/products/vital-signs-analysis/product/integration-service.html)
- mBCA 555: 24-second measurement. Ultrasonic height measurement is an option. **Price on request** — [seca mBCA 555](https://www.seca.com/en_gb/products/all-products/product-details/seca555.html); [Brochure](https://www.seca.com/fileadmin/documents/Brochures/seca_brochure_mBCA-555_4pager_en.pdf)

**Evolt 360 (BIA, not a 3D scanner)**
- Evolt advertises "API integration with major third party applications" but publishes no developer docs or prices — [evolt360.com](https://evolt360.com/?p=182527)
- EGYM lists the Evolt 360 as compatible with cloud connection and a **$0 partner setup fee** — [EGYM Body Analysis](https://us.egym.com/cloud/body-analysis)
- Evolt's knowledge base says scanner pricing depends on the business model, including a subscription option — [Evolt KB – How do I price my scanner](https://knowledge.evolt360.com/knowledge/how-do-i-price-my-scanner)
- Hardware list price is **not public** (a ShapeScale guide quotes it on a discovery call). The $8–12k figure from sourcifychina is unreliable — [ShapeScale – Evolt 360 guide](https://business.shapescale.com/content/posts/evolt-360-guide)
- Partnerships reported with F45, Anytime Fitness, HCF and KPMG (competitor-authored source) — [ShapeScale guide](https://business.shapescale.com/content/posts/evolt-360-guide)
- Gyms charge about $45 per scan to non-members — [Dardanup ERC](https://erc.dardanup.wa.gov.au/fitness/24-hour-gym/evolt-360-body-composition-scans.aspx)

**Styku (3D optical scanner)**
- Plans: **Access $199/month**, **Elite $349/month** (promo, regular $499), **Enterprise custom**.
- The **Styku API** comes in Standard, Pro (adds **webhooks**, async) and Enterprise (batch profile retrieval, **Create Profile API**) tiers.
- Health Screen per-scan credits cost the same across plans.
- [Styku – Plans](https://www.styku.com/plans)

**Fit3D, Accuniq, Charder, Omron HBF**
- Not researched successfully within budget. No sourced findings.

### Inferences
- Clinical devices (Tanita, Seca) suit file- or HL7-based ingestion through a local agent or EMR middleware.
- Cloud-first vendors (InBody LB Web, Evolt, Styku, EGYM) suit webhook/API ingestion. Styku's documented webhooks and Create Profile API make it one of the more developer-friendly options on paper.

### Gaps
- No sourced data for Fit3D, Accuniq, Charder or Omron HBF integration and pricing.
- Tanita's API details (whether TANITA PRO's "API" is a local or cloud API) are unknown.
- The user-identification model on Tanita, Seca and Evolt shared devices was not documented in the sources I fetched.

## 4. Known integrations with gym and coaching software

### Takeaway
InBody's LB Web has documented integrations with Trainerize, ClubReady, dotFIT, FitProTracker, Smartabase/Teamworks, PNOĒ and others. Evolt connects to EGYM. This shows facility-level, webhook-based pushes are a proven pattern.

### Cited Findings
- InBody LB Web partner guides: **Trainerize, ClubReady, dotFIT, FitProTracker, Smartabase/Teamworks AMS, Prospyr, PNOĒ, BodySite, Heads Up Health, OptiMantra** — [LB Web API FAQ folder](https://lbwebfaq.inbodyusa.com/support/solutions/folders/69000564938)
- The Trainerize–InBody integration matches on mobile number and needs the Trainerize API enabled — [LB Web FAQ – Trainerize](https://lbwebfaq.inbodyusa.com/support/solutions/articles/69000833516-inbody-trainerize-integration)
- Trainerize API access is said to be limited to the **Studio/Enterprise** plans; Studio is about $248–250/month (third-party figures) — [apis.io / api-evangelist on GitHub](https://github.com/api-evangelist/trainerize); [Mindbody marketplace – Trainerize](https://integrations.mindbodyonline.com/partners/trainerize)
- EGYM cloud lists Evolt 360 as a compatible body-analysis device — [EGYM](https://us.egym.com/cloud/body-analysis)

### Inferences
- Trainerize's "match by phone, no backfill of history" design is a useful template for a new app integrating with InBody.

### Gaps
- Not verified: TrueCoach, Mindbody, Exercise.com, Virtuagym and ABC Fitness native integrations with InBody, Tanita or Evolt.

## 5. Data model, measurement frequency and accuracy

### Takeaway
LB Web lets members see their full InBody history and trends. The exact per-measurement field list for the API was **not found publicly**.

### Cited Findings
- LB Web shows "client test histories and health data trends" plus business analytics — [InBody USA – LookinBody Web](https://inbodyusa.com/products/lookinbody-web/)
- seca mBCA measures in 24 seconds — [seca 555](https://www.seca.com/en_gb/products/all-products/product-details/seca555.html)

### Inferences
- Expected fields, typical of InBody result sheets (weight, BMI, percent body fat, skeletal muscle mass, visceral fat level, segmental lean/fat, phase angle on some models), are background knowledge. They are **not verified against API docs**.

### Gaps
- No API field list, measurement-frequency guidance or consumer-vs-pro accuracy studies were collected in this pass.
