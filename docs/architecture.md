# Architecture and operating notes

## Ownership by system

| System | Responsibility |
| --- | --- |
| Website and form | Customer interaction and confirmed submission callback |
| GTM and GA4 | Versioned, non-personal behavioural and conversion events |
| HubSpot | Contact record and qualified deal |
| Airtable | Operating record, QA history and review state |
| Make | Validation, duplicate handling, exceptions and approved routing |
| Playwright | Browser-level contract checks |

## Event contract

Every event carries `event_version` and `page_path`. Project views and contact actions add only the context required to distinguish the interaction. Form events add `form_name` and `submission_id`.

The blocked analytics fields include names, email addresses, phone numbers and free-text messages. The harness also inspects outgoing analytics requests for common email and phone patterns.

## Qualification boundary

Validation and deduplication can run automatically. Creating and associating a deal cannot. Make prepares the state required for the decision, while the qualification field records the human approval.

## Failure handling

| Condition | Route |
| --- | --- |
| Confirmed and valid | Create or update the operating record |
| Duplicate identifier | Retain one canonical record and flag the duplicate |
| Missing required data | Hold for correction |
| Ambiguous mapping | Hold for review |
| Qualified | Create or associate the HubSpot deal |

## Maintenance

Event changes should update the versioned contract and the Playwright expectations together. Provider-field changes should be tested against controlled records before the live Make route is modified.
