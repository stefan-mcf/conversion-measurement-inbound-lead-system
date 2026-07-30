# Conversion Measurement and Inbound Lead System

A live enquiry and measurement path connecting the SM Systems website, Google Tag Manager, Google Analytics 4, HubSpot, Airtable and Make.

The implementation uses one submission identifier across analytics and lead operations, keeps personal fields out of analytics, and holds deal creation behind a human qualification decision.

| | |
| --- | --- |
| Status | Live SM Systems system |
| Role | System design, implementation, CRM, automation and measurement QA |
| Stack | Next.js, Playwright, GTM, GA4, HubSpot, Airtable, Make |
| Project page | [smsystems.au/work/conversion-measurement-inbound-lead-system](https://smsystems.au/work/conversion-measurement-inbound-lead-system/) |

## Operating problem

A successful form confirmation does not guarantee that the systems behind it agree. Analytics can count one enquiry twice, CRM and operational records can lose their relationship, and automation can promote an unqualified contact into a deal.

This path treats a confirmed form callback as the conversion boundary. The same stable identifier then follows the enquiry through HubSpot, Airtable and Make without putting the customer's name, email address, phone number or message into the analytics payload.

## System flow

```text
successful website enquiry
          │
          ├── versioned analytics event
          │
          ▼
stable submission identifier
          │
          ├── HubSpot contact
          ├── Airtable operating record
          └── Make routing decision
                       │
                       ▼
              human qualification
                       │
                       ▼
                 HubSpot deal
```

## Measurement contract

Seven non-personal events cover page views, project views, important contact actions, form start and confirmed lead generation. `generate_lead` is emitted only after the form provider reports success.

The included Playwright harness checks:

- required event parameters;
- exactly-once delivery for conversion events;
- personal-field names in data-layer objects;
- email and phone patterns in analytics requests;
- fixture and live-site profiles;
- JSON, Markdown and HTML reporting.

## Duplicate-event repair

The first end-to-end browser run recorded two `generate_lead` events after one successful submission. The customer-facing page looked correct, so the fault would not have been visible through ordinary form testing.

The harness isolated two listeners emitting the same conversion. After the second path was removed, the same scenario passed with one delivery and no personal-data findings. The duplicate fixture remains in this repository as a regression case.

![Duplicate event failure beside the repaired exactly-once result](assets/event-qa-repair.png)

## Operating controls

- The form callback, not a button click, defines a completed enquiry.
- The submission identifier joins analytics and operational records.
- Duplicate, malformed and review-required records follow separate Make routes.
- Deal creation waits for an explicit qualification state.
- QA results remain available as structured run records.

![Versioned event design](assets/versioned-events.png)

![Human-gated routing in Make](assets/human-gated-routing.png)

## Run the event checks

```bash
npm install
npm run qa
```

The duplicate regression is expected to exit with a failure:

```bash
npm run qa:duplicate
```

Use the live-site profile only against a site you are authorised to test:

```bash
node qa/event-qa.mjs \
  --url https://example.com/ \
  --profile site-smoke \
  --out qa-output/live-site.json
```

## Result

The live path now gives website delivery, measurement, CRM and lead operations a shared reference. It also makes an analytics defect testable before reporting or qualification depends on it.

The retained data includes commissioning traffic and ordinary site activity. No conversion-rate, advertising-attribution, revenue or production-volume claim is made from that data.

## Repository contents

```text
assets/          selected implementation screens
docs/            architecture and operating notes
qa/              Playwright event-quality harness and regression fixtures
package.json     local QA commands
```

[Architecture and operating notes](docs/architecture.md)
