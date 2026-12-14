# Zenskar Website Testing Workflow

**Site:** https://www.zenskar.com
### Device & browser matrix
| Surface | How | Frequency |
|---|---|---|
| Desktop (Chromium) | In-app browser, 1280×800 | Every run |
| iOS-size mobile | Viewport emulation 375×812 | Weekly (form pages + scheduler) |
| Android-size / tablet | Viewport emulation 768×1024 + mobile width variants | Weekly |
| Real iOS Safari / Android Chrome | **Cannot be automated from this environment** — emulation covers responsive layout/usability, not engine-specific bugs. Manual spot-check on real devices monthly or after big releases. | Manual |
| Firefox / Safari / Opera / Arc (playbook list) | Not available in the in-app browser (Chromium only). Manual spot-check when needed. | Manual |

---

## Suite 1 — Page loading (weekly; daily runs only the home-page media check L2)

Pages: `/` · `/book-a-demo` · `/pricing` · `/product-tour` · `/try-for-free` · `/thank-you`

| # | Check | Expected |
|---|---|---|
| L1 | Each page loads without errors | HTTP 200, content renders, no JS console errors (ignore known third-party noise, e.g. the Leadsy tag) |
| L2 | Images/videos all load (**daily: home page only**) | Every media URL extracted from the DOM returns HTTP 200. **The count varies with viewport and lazy-load state (observed 66–95 on the same day) — count drift is NOT a failure; only a non-200 URL is** |
| L3 | Repeat on mobile viewport (375×812) | Layout intact: no overflow, no hidden fields, form usable, tap targets reachable |

## Suite 2 — Demo CTAs & form validation (weekly)

### 2.1 CTA redirect spot-check
Spot-check any 2 "Book a Demo" buttons (hero, mid-page, bottom CTA) → land on `/book-a-demo`. (Daily runs already exercise the 3 fixed entry points end-to-end, so this is a weekly extra for the remaining buttons.)

### 2.2 Form validation — `/book-a-demo`
Live fields: First name · Business email* · Employee Size* · Location* · consent checkbox · "Proceed to Book".

| # | Test | Expected |
|---|---|---|
| V1 | Blank email → submit | Warning shown |
| V2 | Blank name → submit | Warning shown *(playbook expects this; note: DOM doesn't mark name required on this form — if no warning appears, log it as a finding, not a pass)* |
| V3 | Personal email (`tester@example.com`, `tester@example.com`) | Rejected — business-email warning. Review and record current behavior. |
| V4 | Valid work-style email accepted (`tester@example.com`) | Accepted |
| V5 | Dropdowns left on placeholder | Warnings shown |
| V6 | Warning styling: visible, legible, disappears once field is corrected | Behaves per playbook |

*(Playbook also lists a "company field blank" warning — the live forms have no company field; Employee Size/Location have replaced it. Flagged to keep doc and site in sync.)*

### 2.3 Form validation — `/pricing`


### 2.4 Other forms
`/product-tour` and `/try-for-free` forms: run V1, V3, V4 (weekly).

## Suite 3 — RevenueHero booking (daily — run once per entry point, 3 bookings total)

| # | Check | Expected |
|---|---|---|
| R1 | Scheduler loads after valid submit | Calendar renders within a few seconds |
| R2 | Autopopulated fields | Name/email carried from the form into RevenueHero |
| R3 | Slots available | At least one bookable slot exists (same-day or next available) |
| R4 | Click a time slot | **Books instantly — there is no review/confirm step** (Review and record current behavior. |
| R5 | Confirmation screen | Correct AE, date/time, Google Meet, participants shown |
| R6 | Thank-you page redirection | Redirect to `/thank-you` — **not observable via the top-level iframe workaround; spot-check manually on a real browser occasionally** |
| R7 | Mobile viewport pass (weekly) | Scheduler responsive and usable at 375×812 |
| R8 | Slot inventory decrements | A just-booked slot no longer appears for the next booking in the same run |

## Suite 4 — Backend verification: HubSpot (daily, after the bookings)

Check the approved test contact in HubSpot.

| # | Check | Expected |
|---|---|---|
| B1 | Contact updated | `lastmodifieddate` moves to the submission time |
| B2 | One form submission per booking recorded | Correct form (book-a-demo  vs pricing ), correct timestamps |
| B3 | Captured field values match what was entered | firstname, email, employee_size, country_revenue_hero (+ annualrevenue on pricing). *The official doc also expects "Company" and Lead-source "Book Demo V2" — the live forms have no Company field and that lead-source wasn't observed in the payload; treat as a doc/mapping question for Nimisha, NOT a run failure* |
| B4 | Meetings created + associated with contact | One per booking at the booked slots, assigned to the routed AE. **Sync lags ~15+ min — report PENDING SYNC, not FAIL** (verified: morning bookings appeared later the same day) |

Notify the calendar owner and remove test bookings.

## Suite 5 — Chatbot booking (weekly)

HubSpot chat widget (bottom-right, all key pages).

| # | Check | Expected |
|---|---|---|
| CB1 | Widget loads and opens | Chat panel renders |
| CB2 | Demo-booking path reachable in conversation | Scheduler/booking option offered |
| CB3 | Complete a booking via chatbot | Booking succeeds, details correct |
| CB4 | Post-booking behavior | Review and record current behavior. |

## Suite 6 — Content & component health (weekly)

Key pages: media loads (HTTP 200 on extracted URLs), videos playable (Wistia), nav dropdowns work, tabs/carousels respond.
Full sweep: solutions pages (Subscriptions, Usage-Based Pricing), feature pages (Billing, RevRec, Analytics, Collections/AR, Metering), `/integrations`, `/why-zenskar`, testimonials render, hero + nav CTA text correct.

## Suite 7 — Weekly checks

| # | Check | Expected |
|---|---|---|
| W1 | All header/nav links → 200 | No broken links |
| W2 | All footer links → 200 (~40 links; automatable via HTTP checks) | No broken links; Careers (Notion), docs, compliance, socials resolve |
| W3 | Blog + webinar pages | No irregularities: pages load, images render, no layout breaks |
| W4 | Newsletter form edge cases (footer + pricing + other pages) | Empty submit blocked; personal email rejected with a message; box renders on all pages incl. fundraising page. Review and record current behavior. |

---

## Reporting format (per run)

**Daily run** (save as `runs/run-YYYY-MM-DD-HHMM.md`):

```
# Run: YYYY-MM-DD HH:MM IST · Daily test
## Overall: PASS / FAIL — <no new issues | N new issues>

| # | Check | Result |
| 1 | Home page images | PASS/FAIL (N media URLs checked, failures listed) |
| 2 | Footer newsletter | PASS/FAIL (thank-you shown? recorded in HubSpot?) |
| 3a | Home CTA → /book-a-demo → booking | BOOKED — <AE, date, time IST> / FAIL at <step> |
| 3b | Pricing "Talk to us" → booking | BOOKED — … / FAIL at <step> |
| 3c | Pricing top-nav Book a Demo → booking | BOOKED — … / FAIL at <step> |
| 4 | HubSpot | PASS/PENDING SYNC/FAIL (submissions? meetings? values correct?) |

## Notes — anything unusual, known-issue status changes
## Meeting cleanup — AE + slots booked this run
```

**Weekly run:** the daily block above, plus one PASS/FAIL line per suite (2, 5, 6, 7) with failures itemized, and a known-issues status sweep (fixed / still open, by number).