# Conversion Measurement and Inbound Lead System

An enquiry and measurement path connecting the SM Systems website, Google Tag Manager, Google Analytics 4, HubSpot, Airtable and Make.

The implementation uses one submission identifier across analytics and lead operations, keeps personal fields out of analytics, and holds deal creation behind a human qualification decision.

**Status:** Implemented SM Systems enquiry and measurement system; retained commissioning and regression evidence.

**My contribution:** System design, implementation, CRM, automation and measurement QA.

## One enquiry was counted twice

The form looked correct to the visitor, but one successful callback emitted two `generate_lead` events. Browser QA isolated the two listeners. Removing the duplicate listener restored one conversion per callback.

| Local reproduction | Conversion events | Result |
| --- | ---: | --- |
| [Duplicate fixture](qa/fixtures/duplicate.html) | 2 | Deliberate regression failure |
| [Repaired fixture](qa/fixtures/success.html) | 1 | Pass |

The [validation commands](#validation) generate reports under `qa-output/`. The [retained QA comparison](assets/event-qa-repair.png) shows the original repair evidence.

## How it works

### Operating problem

A successful form confirmation does not guarantee that the systems behind it agree. Analytics can count one enquiry twice, CRM and operational records can lose their relationship, and automation can promote an unqualified contact into a deal.

This path treats a confirmed form callback as the conversion boundary. The same stable identifier then follows the enquiry through HubSpot, Airtable and Make without putting the customer's name, email address, phone number or message into the analytics payload.

### System flow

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

### Measurement contract

Seven non-personal events cover page views, project views, important contact actions, form start and confirmed lead generation. `generate_lead` is emitted only after the form provider reports success.

The included Playwright harness checks:

- required event parameters;
- exactly-once delivery for conversion events;
- personal-field names in data-layer objects;
- email and phone patterns in analytics requests;
- fixture and live-site profiles;
- JSON, Markdown and HTML reporting.

### Operating controls

- The form callback, not a button click, defines a completed enquiry.
- The submission identifier joins analytics and operational records.
- Duplicate, malformed and review-required records follow separate Make routes.
- Deal creation waits for an explicit qualification state.
- QA results remain available as structured run records.

## Implementation

```text
assets/          selected implementation screens
docs/            architecture and operating notes
qa/              Playwright event-quality harness and regression fixtures
package.json     local QA commands
```

[Architecture and operating notes](docs/architecture.md)

## Validation

Run the synthetic event harness:

```bash
npm ci
npx playwright install chromium
npm run qa
```

`npm run qa:duplicate` deliberately exits with a failure for the retained duplicate-event regression. It should produce two conversion events rather than being treated as an ordinary passing scenario. Live-site profiles are separate and require an authorized target.

## Scope and current state

The shared submission identifier joins analytics, CRM and operating records. Commissioning traffic and ordinary site activity do not establish conversion lift, advertising attribution, revenue or production volume. Personal fields stay out of the analytics contract.

## Documentation

- [Architecture and operating notes](docs/architecture.md)
- [Evidence index](docs/evidence.md)
- [smsystems.au/work/conversion-measurement-inbound-lead-system](https://smsystems.au/work/conversion-measurement-inbound-lead-system/)
