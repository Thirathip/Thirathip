# A green test can still check the wrong thing.

I'm Thirathip, a Senior QA Engineer in Bangkok with 5+ years in e-commerce, insurance and contact
center systems. I use AI to write tests faster, and I build the evidence that shows whether to trust them.

**[Portfolio](https://thirathip.github.io)** ·
**[Live test report](https://thirathip.github.io/playwright-e2e-demo/)** ·
**[thirathip.ns@gmail.com](mailto:thirathip.ns@gmail.com)**

## $9.99 + $49.99 = $59.980000000000004

A demo shop shows this total at checkout. A test with Backpack and Bike Light misses it, because that cart
adds up correctly. On the proof page, the failed check sits beside the screenshot that shows it, and a person decides.

[![Proof page: the shop's checkout screenshot beside a failed check, expected 59.98 and received 59.980000000000004](proof.png)](https://thirathip.github.io/qa-proof-pipeline/proof.html#CHK-04)

**[Open this case and decide](https://thirathip.github.io/qa-proof-pipeline/proof.html#CHK-04)** ·
[How it works](https://thirathip.github.io/qa-proof-pipeline/) ·
[Code](https://github.com/Thirathip/qa-proof-pipeline)

## Agree on the test before automating it

Each case shows what to do beside what to expect, and where it came from in the requirement.
Anything the requirement leaves open becomes a question, not a guess.

[![Test case review: one case with its steps beside the expected results, and buttons to agree or ask for a fix](review.png)](https://thirathip.github.io/qa-proof-pipeline/review.html#CHK-03)

**[Try the test case review](https://thirathip.github.io/qa-proof-pipeline/review.html)**

## Bugs I can show you

From **[playwright-e2e-demo](https://github.com/Thirathip/playwright-e2e-demo)**: UI, API and
accessibility tests in three browsers, run in GitHub Actions.

| Where | What happens | What should happen |
| --- | --- | --- |
| Checkout total | `$59.980000000000004` | `$59.98` |
| Sign-in API, wrong password | `200 OK` | `401 Unauthorized` |
| Booking API, missing fields | `500 Internal Server Error` | `400 Bad Request` |

[Read the full bug reports](https://github.com/Thirathip/playwright-e2e-demo/blob/main/docs/BUGS.md)

## 19 of 24 products crash the app

From **[appium-mobile-demo](https://github.com/Thirathip/appium-mobile-demo)**: Android tests in Appium on a public practice
app. A test that always opens the first product never sees the crash.

[Read all six bug reports](https://github.com/Thirathip/appium-mobile-demo/blob/main/docs/BUGS.md)

## What I work with

| Area | Tools |
| --- | --- |
| Automation | Playwright, TypeScript, Appium, GitHub Actions |
| API and data | Postman, Swagger, SQL, MongoDB |
| Test management | Jira, Zephyr Scale |
| AI | Claude Code, for test design and automation |

Certified: ISTQB CTFL v4.0

<sub>The demos run on public practice sites and apps. No employer code or data.</sub>
