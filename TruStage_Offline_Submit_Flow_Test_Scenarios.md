# TruStage Offline Submit Flow - Test Scenarios

**Document Version:** 1.0
**Date:** February 10, 2026
**Reference PRD:** TruStage Offline Submit Flow (Jan'25 - Pankaj Soni)
**Products in Scope:** TS Term, TAWL, GAWL
**Channels:** AA (Agent Assisted), DTC (Direct to Consumer)

---

## Table of Contents

1. [General (New) User Scenarios](#1-general-new-user-scenarios)
2. [Returning User Scenarios](#2-returning-user-scenarios)
3. [Declined User Scenarios](#3-declined-user-scenarios)
4. [User Quits Mid-Interview and Resumes After API Online](#4-user-quits-mid-interview-and-resumes-after-api-online)
5. [DOB / Age Edge-Case Scenarios](#5-dob--age-edge-case-scenarios)
6. [Payment Scenarios](#6-payment-scenarios)
7. [Premium / Coverage Mismatch Scenarios](#7-premium--coverage-mismatch-scenarios)
8. [Lifecycle Email Scenarios](#8-lifecycle-email-scenarios)
9. [Policy Status Scenarios](#9-policy-status-scenarios)
10. [Future Dating Scenarios](#10-future-dating-scenarios)
11. [Analytics & Tracking Scenarios](#11-analytics--tracking-scenarios)
12. [Cross-Channel Scenarios (AA & DTC)](#12-cross-channel-scenarios-aa--dtc)
13. [Document / E-Sign Scenarios](#13-document--e-sign-scenarios)

---

## 1. General (New) User Scenarios

These scenarios cover a brand-new user with no prior TruStage history going through the application flow while TS APIs are down and also when they are up.

### 1.1 Happy Path - API Online (Baseline)

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| GEN-001 | New user completes TS Term application end-to-end with API online | TS APIs are operational; user has no prior TS history | 1. User enters PII (name, DOB, SSN, address) 2. Person research passes 3. Policy ID created on TS 4. User completes interview questions 5. UW decision returned (approved) 6. User selects coverage/quote 7. User adds beneficiary 8. User reviews final look 9. User signs e-sign consent 10. User submits payment 11. Application submitted to TS | Application is submitted successfully. Policy status is "Submitted". Payment is charged. User receives confirmation. |
| GEN-002 | New user completes TAWL application end-to-end with API online | TS APIs are operational; user has no prior TS history | Same as GEN-001 but for TAWL product | Application is submitted successfully for TAWL product. |
| GEN-003 | New user completes GAWL application end-to-end with API online | TS APIs are operational; user has no prior TS history | Same as GEN-001 but for GAWL product | Application is submitted successfully for GAWL product. |

### 1.2 Offline Submit Flow - API Down During Create Application

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| GEN-010 | New user starts application when Create API is down | TS Create API returns 503 | 1. User enters PII 2. Create API fails (503) 3. Offline fallback triggered | PII is stored offline. User is NOT shown any error. Flow continues seamlessly. Policy created within Ethos with carrier policy number = null. |
| GEN-011 | New user starts application when Create API returns 504 Gateway Timeout | TS Create API returns 504 | 1. User enters PII 2. Create API fails (504) 3. Offline fallback triggered | Same as GEN-010. Offline flow is triggered after timeout. |
| GEN-012 | New user starts application when Create API returns 500 Internal Server Error | TS Create API returns 500 | 1. User enters PII 2. Create API fails (500) 3. Offline fallback triggered | Same as GEN-010. Offline flow is triggered after ISE. |
| GEN-013 | New user completes full flow in offline mode (Create API down throughout) | TS Create API is down for the entire session | 1. User enters PII (stored offline) 2. Policy created in Ethos (carrier policy# = null) 3. Interview questions served from UW authoring 4. Interview responses stored offline 5. UW triggers pending decision ("In Review") 6. Quotes generated from static rate sheets 7. Beneficiary stored offline 8. Documents created unsigned 9. Payment info, e-sign consent stored 10. User submits | Application is queued. User sees "In Review" status. No errors shown. All data stored for later submission. |
| GEN-014 | Queued application auto-submits when TS API recovers | Application from GEN-013 is queued; TS API comes back online | 1. Ethos internal trigger detects TS API is operational 2. Queued policies are processed | Application is submitted to TS via Create App API. Person research checks run. If all checks pass, interview decision obtained. If approved, application submitted with all collected info. Carrier policy number assigned. |
| GEN-015 | Multiple users complete offline flow simultaneously and all are queued | TS APIs are down; 5+ users complete applications | Each user completes full offline flow independently | All applications are queued. When API recovers, all are processed in order. No data loss or cross-contamination between applications. |

### 1.3 Offline Submit Flow - API Down During Update

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| GEN-020 | Update API fails during beneficiary patch | TS Update API returns 503 during beneficiary update | 1. User has progressed past interview 2. User adds beneficiary 3. Update API fails | Beneficiary info stored offline. Flow continues without user notification. Beneficiary submitted to TS when API recovers. |
| GEN-021 | Update API fails during interview question patch | TS Update API returns intermittent errors | 1. User answers interview questions 2. Update API fails for one or more patches | Interview responses stored locally. Flow continues. Responses submitted when API recovers. |

### 1.4 Offline Submit Flow - API Down During Submit

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| GEN-030 | Submit API fails at final submission | TS Submit API returns 503 at final step | 1. User completes entire flow 2. User clicks submit 3. Submit API fails | Application is queued in Ethos. User sees "In Review" (pending decision flow). Application auto-submitted when API recovers. |
| GEN-031 | Submit API returns 504 at final submission | TS Submit API returns 504 | Same as GEN-030 but with 504 error | Same as GEN-030. Queued for retry. |
| GEN-032 | Submit API returns 500 at final submission | TS Submit API returns 500 | Same as GEN-030 but with 500 error | Same as GEN-030. Queued for retry. |

### 1.5 Transition from Online to Offline Mid-Flow

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| GEN-040 | API goes down mid-interview (was online during Create) | TS APIs were online at app creation; go down during interview | 1. User creates app (online - carrier policy# assigned) 2. User starts interview 3. API goes down mid-interview 4. Remaining interview served from UW authoring | For in-progress apps (post-approval), offline flow handles gracefully. Interview responses stored offline. Remaining flow continues offline. |
| GEN-041 | API goes down at quote selection stage | TS APIs were online through interview; go down at quote stage | 1. User completes interview (online) 2. API goes down 3. User selects quote | Quotes are generated from static rate sheets. User selects coverage. Coverage stored offline. |
| GEN-042 | API goes down at beneficiary stage | TS APIs online through quotes; go down at beneficiary | 1. User selects quote (online) 2. API goes down 3. User adds beneficiary | Beneficiary info stored offline. Flow continues to final look. |
| GEN-043 | API goes down at final look / e-sign stage | TS APIs online through beneficiary; go down at final look | 1. User gets to final look 2. API goes down 3. User signs and submits | Payment info, e-sign consent, quote updates, beneficiary updates stored. Application queued. |

---

## 2. Returning User Scenarios

These scenarios cover users who have existing coverage or history with TruStage.

### 2.1 Prior Coverage - API Online (Baseline)

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| RET-001 | Returning user with prior TS coverage applies online | User has existing TS coverage; APIs online | 1. User enters PII 2. Person research detects prior coverage 3. Available coverage limits shown 4. User selects coverage within limits 5. Completes flow | Application submitted with coverage within available limits. |
| RET-002 | Returning user selects coverage exceeding available limit (online) | User has existing TS coverage; APIs online | 1. User enters PII 2. Prior coverage detected 3. User tries to select coverage above available | User is restricted to available coverage. Cannot exceed limit. |

### 2.2 Prior Coverage - Offline Flow

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| RET-010 | Returning user with prior coverage applies during API outage | User has prior TS coverage; TS Create API is down | 1. User enters PII 2. Create API fails 3. Offline fallback triggered 4. User selects desired coverage 5. Completes full offline flow | User is allowed to select desired coverage (no validation against prior coverage since API is down). Application queued. |
| RET-011 | Queued app for returning user - selected coverage IS available | RET-010 app queued; API recovers | 1. API recovers 2. App submitted to TS 3. TS confirms selected coverage <= available coverage | Application processed successfully. Policy activated. |
| RET-012 | Queued app for returning user - selected coverage EXCEEDS available | RET-010 app queued; API recovers; selected coverage > available | 1. API recovers 2. App submitted to TS 3. TS returns selected coverage > available coverage | Policy is CLOSED. Lifecycle email sent to user/agent informing them to reapply with available coverage. |
| RET-013 | Returning user with max prior coverage applies offline | User already at maximum TS coverage limit; API down | 1. User enters PII 2. Offline flow triggered 3. User selects additional coverage 4. Completes flow 5. API recovers | On submission to TS, zero additional coverage is available. Policy is closed. Lifecycle email sent to reapply (or informs no additional coverage available). |
| RET-014 | Returning user with partial prior coverage - exact remaining coverage selected | User has partial coverage; API down | 1. User selects exactly the remaining available coverage 2. Flow completes offline 3. API recovers | Submission succeeds. Coverage matches exactly. Policy activated. |
| RET-015 | Returning user with prior coverage on different product | User has TS Term coverage; applies for TAWL offline | 1. User applies for TAWL 2. API is down 3. Completes offline flow 4. API recovers | Cross-product coverage limits checked upon submission. Outcome depends on combined coverage rules. |

### 2.3 Returning User - Multiple Products

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| RET-020 | Returning user has both TS Term and GAWL; applies for TAWL offline | User has TS Term + GAWL; API down | 1. User applies for TAWL 2. Completes offline flow 3. API recovers 4. Total coverage checked | If combined coverage exceeds limits, policy closed with lifecycle email. If within limits, processed normally. |
| RET-021 | Returning user reapplies after offline policy was closed due to coverage mismatch | User previously had offline app closed (RET-012); API now online | 1. User receives lifecycle email 2. User reapplies with available coverage 3. API is online this time | Application processed normally through online flow. User sees correct available coverage. |

---

## 3. Declined User Scenarios

These scenarios cover users who are declined for various reasons - prior declines, bad actor flags, IDV (IDeology) check failures, and UW declines.

### 3.1 Prior Decline - API Online (Baseline)

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| DEC-001 | User with prior TS decline applies online | User has prior decline on record; APIs online | 1. User enters PII 2. Person research detects prior decline 3. User is declined immediately | User is declined upfront. Application cannot proceed. |

### 3.2 Prior Decline - Offline Flow

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| DEC-010 | User with prior decline applies during API outage | User has prior TS decline; Create API down | 1. User enters PII 2. Create API fails 3. Offline fallback triggered 4. PII stored offline 5. User completes entire offline flow (interview, quote, beneficiary, submit) | User is NOT declined upfront (no API to check). Flow completes. Application queued. User sees "In Review". |
| DEC-011 | Queued app for prior-declined user is processed when API recovers | DEC-010 app queued; API recovers | 1. API recovers 2. Create App API called 3. Person research detects prior decline | Policy is CLOSED. Lifecycle email sent to user with reason: "Declined due to prior declines with TS". |
| DEC-012 | User with prior decline completes offline flow, pays, then gets declined post-submission | DEC-010 flow; payment info collected | 1. User completes flow with payment info 2. App queued 3. API recovers 4. Prior decline detected | Policy closed. Payment is NOT charged (payment only after successful TS submission). Decline email sent. |
| DEC-013 | User with prior decline on TS Term applies for TAWL offline | Prior decline on TS Term; API down; applies for TAWL | 1. User applies for TAWL product 2. Offline flow completes 3. API recovers | Check if prior decline on one product blocks another product. If yes, policy closed with decline reason. |

### 3.3 Bad Actor - Offline Flow

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| DEC-020 | Bad actor flagged user applies during API outage | User is flagged as bad actor in TS; API down | 1. User enters PII 2. Offline fallback triggered 3. PII stored 4. User completes entire offline flow | User is NOT blocked upfront. Flow completes normally. Application queued. |
| DEC-021 | Queued app for bad actor is processed when API recovers | DEC-020 app queued; API recovers | 1. API recovers 2. Create App API called 3. Bad actor flag detected | Policy is CLOSED. Submission is not allowed. Lifecycle email sent with decline reason. |
| DEC-022 | Bad actor completes offline flow for multiple products | Bad actor applies for TS Term + GAWL offline | 1. User completes two applications offline 2. API recovers | Both policies closed upon submission. Both decline emails sent. |

### 3.4 IDeology (IDV) Check Failure - Offline Flow

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| DEC-030 | User who would fail IDV check applies during API outage | User would fail IDeology identity verification; API down | 1. User enters PII 2. Offline fallback triggered 3. User completes entire offline flow | User is NOT declined upfront. Flow completes. Application queued. |
| DEC-031 | Queued app for IDV-failing user is processed when API recovers | DEC-030 app queued; API recovers | 1. API recovers 2. Create App API called 3. IDeology check fails | Policy is CLOSED. Lifecycle email sent with reason: "Declined due to IDV". |
| DEC-032 | User with borderline IDV score applies offline, then passes on submission | User has borderline IDV score; API was down | 1. User applies offline 2. API recovers 3. IDV check re-run 4. User passes this time | Application proceeds. IDV pass allows continuation. Policy submitted successfully if all other checks pass. |

### 3.5 UW Decline - Offline Flow

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| DEC-040 | User whose interview responses would result in UW decline applies offline | User's answers lead to UW decline; API down | 1. User completes interview offline 2. Pending decision shown ("In Review") 3. API recovers 4. Interview submitted to TS | TS returns UW decline. Policy CLOSED. Lifecycle email sent with reason: "UW declined". |
| DEC-041 | User with marginal UW answers applies offline - approved on TS submission | Borderline UW answers; API down | 1. User completes offline flow 2. API recovers 3. Interview responses submitted 4. TS returns approval | Application proceeds to submission. Payment charged. Policy activated. |
| DEC-042 | User gets UW decline post offline submission - verify payment not charged | UW decline expected; API down | 1. User completes flow with payment info 2. App queued 3. API recovers 4. UW decline returned | Payment is NOT charged. Policy closed. Decline email sent. |

### 3.6 Multiple Decline Reasons

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| DEC-050 | User has both prior decline AND bad actor flag | User has prior decline + bad actor flag; API down | 1. User completes offline flow 2. API recovers 3. Both flags triggered | Policy closed. Lifecycle email sent with appropriate decline reason(s). |
| DEC-051 | User has prior decline AND fails IDV | Prior decline + IDV failure; API down | 1. Completes offline flow 2. API recovers | Policy closed. First check that fails triggers closure. Appropriate decline email sent. |

---

## 4. User Quits Mid-Interview and Resumes After API Online

These scenarios cover users who abandon the application partway through and come back later, possibly after the TS API has recovered.

### 4.1 Quit During Interview - Resume While API Still Offline

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| QUIT-001 | User quits at interview question 3 of 10, resumes in offline mode | User started offline flow; quit at Q3; API still down | 1. User enters PII (offline) 2. Policy created in Ethos 3. User answers Q1, Q2, Q3 4. User closes browser/app 5. User returns later (API still down) 6. User resumes from Q4 | Interview progress is saved. User resumes from Q4 without re-answering Q1-Q3. Offline flow continues. |
| QUIT-002 | User quits at interview question 1 (first question), resumes offline | User quit immediately after first question | 1. User answers Q1 2. Quits 3. Resumes (API still down) | User resumes from Q2. Q1 answer preserved. |
| QUIT-003 | User quits after PII entry but before interview, resumes offline | PII stored; no interview started; API down | 1. User enters PII 2. Policy created in Ethos 3. User quits 4. User returns (API still down) | PII is preserved. User starts interview from Q1. Offline flow continues. |

### 4.2 Quit During Interview - Resume After API Comes Online

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| QUIT-010 | User quits at Q5, resumes after API recovers | User in offline flow; quit at Q5; API now online | 1. User was in offline flow 2. Quit at Q5 3. API recovers 4. User returns | Application transitions to online mode. Previously stored PII submitted to TS Create API. Person research checks run. If all pass, carrier policy# created. Interview continues from Q6 (or Q5 if Q5 was not fully saved) using TS online interview flow. |
| QUIT-011 | User quits at Q5, API recovers, user resumes, and passes person research | Same as QUIT-010 but user passes all checks | 1. User returns 2. PII submitted to TS 3. Person research passes 4. Policy created on TS 5. Interview continues online from saved progress | Flow transitions seamlessly to online. User completes remaining interview online. Quote from TS API (not static sheets). Beneficiary submitted via TS API. Normal online submission. |
| QUIT-012 | User quits at Q5, API recovers, user resumes, but FAILS person research (prior decline) | Same as QUIT-010 but user has prior decline | 1. User returns 2. PII submitted to TS 3. Prior decline detected | User is declined at this point. Policy closed. Decline email sent. User cannot continue. |
| QUIT-013 | User quits at Q5, API recovers, user resumes, but FAILS IDV check | Same as QUIT-010 but user fails IDV | 1. User returns 2. PII submitted to TS 3. IDV check fails | User is declined. Policy closed. IDV decline email sent. |
| QUIT-014 | User quits at Q5, API recovers, user resumes, detected as bad actor | Same as QUIT-010 but user is bad actor | 1. User returns 2. PII submitted to TS 3. Bad actor detected | User is declined. Policy closed. Decline email sent. |
| QUIT-015 | User quits at Q5, API recovers, user resumes, prior coverage detected and coverage exceeds available | User has prior coverage; selected coverage too high | 1. User returns 2. PII submitted to TS 3. Prior coverage detected 4. Selected coverage > available | Policy closed. User informed to reapply with available coverage. |

### 4.3 Quit After Interview but Before Submission

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| QUIT-020 | User quits after interview, before quote selection, resumes after API online | Interview completed offline; quit before quotes; API now online | 1. User returns 2. PII submitted to TS 3. If checks pass, carrier policy# created 4. Interview responses submitted 5. UW decision returned (online) 6. User sees real quotes from TS API | User gets actual TS quotes (not static rate sheets). If UW approves, user selects coverage and continues online. |
| QUIT-021 | User quits after quote selection, before beneficiary, resumes after API online | Quote selected offline; API now online | 1. User returns 2. Application transitions to online 3. Quote revalidated via TS API 4. If premium matches, continue. If not, handle mismatch | If premium matches, user adds beneficiary online. If mismatch, follow premium mismatch rules (close policy or update final look). |
| QUIT-022 | User quits after beneficiary entry, before final look, resumes after API online | Beneficiary stored offline; API now online | 1. User returns 2. Application transitions to online 3. All offline data submitted to TS 4. User reaches final look | Documents generated with actual TS data. User reviews, signs, and submits online. |
| QUIT-023 | User quits at e-sign / final look, resumes after API online | User was at final look in offline mode; API now online | 1. User returns 2. Application transitions to online 3. Premium reconfirmed via TS fetch quotes 4. User signs and submits | If premium matches, submission proceeds normally. If premium changed, mismatch handling applies. |

### 4.4 Quit and Resume - Edge Cases

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| QUIT-030 | User quits and resumes multiple times (API toggles on/off) | API goes down, up, down, up during user's sessions | 1. User starts offline 2. Quits 3. Resumes (API online briefly) 4. Quits again 5. API goes down again 6. Resumes offline | Application data is consistent. No duplicate entries. Last saved state is accurately restored. |
| QUIT-031 | User quits mid-interview; another user with same PII starts new app | Two users, same PII, overlapping sessions | 1. User A starts offline, quits at Q5 2. User B starts with same PII (API online) | Two separate applications created. No data conflict. Each tracked independently. |
| QUIT-032 | User quits mid-interview, resumes after API online, and API goes down again during resumed session | Intermittent API availability | 1. User resumes after API online 2. PII submitted to TS successfully 3. API goes down again during interview | Application has carrier policy# now. Remaining interview continues in offline mode. Hybrid data handling. |
| QUIT-033 | User quits immediately after PII entry, waits 30+ days, then resumes | Long delay between sessions | 1. User enters PII offline 2. Quits 3. Returns after 30 days (API online) | Check if application/session has expired. If expired, user must start fresh. If not expired, resume with stale-data handling. |

---

## 5. DOB / Age Edge-Case Scenarios

Date of birth drives eligibility, product selection, premium calculation, and age-change edge cases. These scenarios exhaustively cover DOB boundaries.

### 5.1 Minimum and Maximum Age Boundaries

| TC ID | Scenario | DOB | Age at Application | Preconditions | Expected Result |
|-------|----------|-----|-------------------|---------------|-----------------|
| DOB-001 | User at minimum eligible age for TS Term | DOB = exactly min age (e.g., 18 years ago today) | 18 (if min is 18) | API online | Application proceeds. Premiums calculated for age 18. |
| DOB-002 | User one day below minimum age for TS Term | DOB = min age - 1 day (e.g., 17 years 364 days) | 17 | API online | User is ineligible. Application cannot proceed for TS Term. |
| DOB-003 | User at maximum eligible age for TS Term | DOB = exactly max age (e.g., 75 years ago today) | 75 (if max is 75) | API online | Application proceeds. Premiums calculated for age 75. |
| DOB-004 | User one day above maximum age for TS Term | DOB = max age + 1 day | 76 (if max is 75) | API online | User is ineligible. Application cannot proceed for TS Term. |
| DOB-005 | User at minimum eligible age for TAWL | DOB = min age for TAWL | Min age for TAWL | API online | Application proceeds for TAWL. |
| DOB-006 | User at maximum eligible age for TAWL | DOB = max age for TAWL | Max age for TAWL | API online | Application proceeds for TAWL. |
| DOB-007 | User at minimum eligible age for GAWL | DOB = min age for GAWL | Min age for GAWL | API online | Application proceeds for GAWL. |
| DOB-008 | User at maximum eligible age for GAWL | DOB = max age for GAWL | Max age for GAWL | API online | Application proceeds for GAWL. |
| DOB-009 | User one day below minimum age for TAWL | DOB = min age for TAWL - 1 day | Below min | API online | User ineligible for TAWL. |
| DOB-010 | User one day above maximum age for GAWL | DOB = max age for GAWL + 1 day | Above max | API online | User ineligible for GAWL. |

### 5.2 Age Boundaries in Offline Flow

| TC ID | Scenario | DOB | Preconditions | Expected Result |
|-------|----------|-----|---------------|-----------------|
| DOB-020 | Min-age user applies offline | DOB = min eligible age; API down | User enters PII offline. Flow proceeds with static rate sheet for min age. On API recovery, age verified. If still eligible, submitted. |
| DOB-021 | Max-age user applies offline | DOB = max eligible age; API down | User enters PII offline. Flow proceeds. On API recovery, age verified. If still eligible, submitted. |
| DOB-022 | Below-min-age user applies offline (no validation) | DOB = below min age; API down | User enters PII offline. Since no TS API validation, flow proceeds. On API recovery, age check fails. Policy closed. Decline email sent. |
| DOB-023 | Above-max-age user applies offline (no validation) | DOB = above max age; API down | Same as DOB-022. Policy closed on submission. Decline email sent. |

### 5.3 Age Change Between Ethos Submission and TS Submission (Critical Edge Case)

| TC ID | Scenario | DOB | Preconditions | Steps | Expected Result |
|-------|----------|-----|---------------|-------|-----------------|
| DOB-030 | User's age changes (birthday) between offline submission and TS submission | DOB causes birthday between Ethos submit date and TS submit date | User submits to Ethos on Day X; birthday is Day X+1; API recovers on Day X+2 | 1. User applies offline on Feb 9 2. User's birthday is Feb 10 (turns 46) 3. API recovers on Feb 11 4. App submitted to TS | Age at TS submission = 46 (different from Ethos submission age of 45). Policy is CLOSED. Lifecycle email sent to agent and client to reapply. Premium recalculation needed. |
| DOB-031 | User's age change causes ineligibility | DOB causes user to exceed max eligible age between Ethos and TS submission | 1. User at max age on Ethos submission day 2. Birthday passes 3. API recovers | User is now ABOVE max age for the product. Policy closed. Lifecycle email to reapply (though user is now ineligible for this product). |
| DOB-032 | User's age change causes premium band change (higher premium) | Birthday moves user to next premium age band | 1. User submits offline at age 44 2. Birthday passes (turns 45) 3. API recovers 4. Quotes from TS reflect age 45 premium | Premium mismatch detected. If delta exists: close policy and send reapply email (P0) OR send email to reconfirm updated premium on final look (P1). |
| DOB-033 | User's age changes but premium remains same (within same band) | Birthday passes but age bands don't change premium | 1. User submits offline 2. Birthday passes 3. Premium for new age = same as old age | No mismatch. Application submitted successfully. |
| DOB-034 | User submits offline, API is down for 30 days, age changes | Extended outage; 30-day gap | 1. User submits offline 2. API down for 30 days 3. User ages significantly (birthday passes) 4. API recovers | Age change detected. Policy closed. User notified to reapply. |
| DOB-035 | User submits offline on their birthday (boundary day) | DOB = today (user's birthday) | 1. User applies on their birthday 2. API is down 3. API recovers next day | Check if age was calculated at start of birthday or end. Ensure consistency between Ethos and TS age calculation. |

### 5.4 DOB-Driven Premium Calculations (Offline vs Online)

| TC ID | Scenario | DOB | Preconditions | Expected Result |
|-------|----------|-----|---------------|-----------------|
| DOB-040 | Verify offline static rate sheet matches TS rate for age 25 | DOB = 25 years ago | API down; rate sheet used | Premium from static rate sheet for age 25 should match TS API rate for age 25 (assuming no rate change). |
| DOB-041 | Verify offline static rate sheet matches TS rate for age 50 | DOB = 50 years ago | API down; rate sheet used | Premium from static rate sheet for age 50 should match TS API rate for age 50. |
| DOB-042 | Verify offline static rate sheet matches TS rate for age 65 | DOB = 65 years ago | API down; rate sheet used | Premium from static rate sheet for age 65 should match TS API rate for age 65. |
| DOB-043 | Rate sheet is outdated - TS changed rates since last update | Rate sheet last updated 30 days ago; TS updated rates 10 days ago | API down; outdated rate sheet used | Premium mismatch on submission. Policy closed with reapply email (P0) or reconfirmation flow (P1). |
| DOB-044 | All age bands verified end-to-end (offline vs online premium comparison) | Multiple DOBs covering every age band | API down; then recovered | For each age band, compare static rate sheet premium vs TS API premium. Flag any mismatches. |

### 5.5 Special DOB Values

| TC ID | Scenario | DOB | Expected Result |
|-------|----------|-----|-----------------|
| DOB-050 | Leap year birthday - Feb 29 | Feb 29, 2000 (or any leap year) | Age calculated correctly. On non-leap years, birthday treated as Feb 28 or Mar 1 per system rules. Premium calculated correctly. |
| DOB-051 | Leap year birthday - age change edge case in offline flow | Feb 29, 1996 (user turns 30 on Feb 29, 2026) | If offline submission on Feb 28 and API recovers on Mar 1, verify age calculation. Is user 29 or 30? |
| DOB-052 | DOB is January 1 (new year boundary) | Jan 1, 2001 | Age changes on Jan 1. If offline submission Dec 31 and API recovers Jan 2, age has changed. Handle accordingly. |
| DOB-053 | DOB is December 31 (end of year boundary) | Dec 31, 2000 | Age changes on Dec 31. Verify correct age calculation across year boundary. |
| DOB-054 | Very young eligible applicant (exact min age, born today years ago) | Exactly min age today | Premiums should reflect youngest eligible rate. |
| DOB-055 | Very old eligible applicant (exact max age, born today years ago) | Exactly max age today | Premiums should reflect oldest eligible rate. |
| DOB-056 | DOB entered with wrong format / invalid date (e.g., 13/32/1990) | Invalid date | Validation error shown. Application does not proceed (online or offline). |
| DOB-057 | DOB far in the future (e.g., 2030) | Future date | Validation error. Application does not proceed. |
| DOB-058 | DOB of a very old person (e.g., 120 years old) | DOB = 120 years ago | User above max age for all products. Application rejected. |
| DOB-059 | DOB of a newborn (less than 1 year old) | DOB = 6 months ago | User below min age for all products. Application rejected. |

### 5.6 Age-Based Product Routing

| TC ID | Scenario | DOB / Age | Preconditions | Expected Result |
|-------|----------|-----------|---------------|-----------------|
| DOB-060 | User eligible for TS Term but not TAWL/GAWL based on age | Age within TS Term range but outside TAWL/GAWL range | API down | Offline flow proceeds for TS Term only. On recovery, correctly routed. |
| DOB-061 | User eligible for GAWL but not TS Term based on age | Age within GAWL range but outside TS Term range | API down | Offline flow proceeds for GAWL. On recovery, correctly routed. |
| DOB-062 | User eligible for all three products based on age | Age within range for TS Term, TAWL, GAWL | API down | User can apply for any product. Offline flow works for whichever is selected. |
| DOB-063 | User at boundary age eligible for one product, applies for wrong product offline | Age = max for TS Term; user applies for TS Term offline; birthday passes | On recovery, user is now above max age for TS Term. Policy closed. |

---

## 6. Payment Scenarios

Payment is only charged AFTER successful submission to TS, similar to the existing pending decision flow.

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| PAY-001 | Payment collected after successful offline-to-TS submission | App submitted offline; approved by TS on recovery | 1. User provides payment info during offline flow 2. App queued 3. API recovers 4. All checks pass 5. App submitted to TS 6. Approved | Payment is charged ONLY after successful TS submission. User receives confirmation. |
| PAY-002 | Payment NOT charged when offline app is declined on TS submission | App submitted offline; declined by TS on recovery | 1. User provides payment info 2. App queued 3. API recovers 4. App declined (any reason) | Payment is NOT charged. User notified of decline. |
| PAY-003 | Payment fails after successful TS submission (card declined) | App approved by TS; payment card is invalid/declined | 1. App approved 2. Payment attempted 3. Card declined | User is notified about failed payment. User must retry payment after IPF (Initial Premium Failure) is received. Similar to pending decision flow. |
| PAY-004 | Payment info becomes stale (card expired) during extended offline queue | User's card expires between offline submission and API recovery | 1. User provides card info (valid at time) 2. App queued for weeks 3. Card expires 4. API recovers 5. App approved 6. Payment attempted | Payment fails (expired card). User notified to update payment method. Policy not activated until payment succeeds. |
| PAY-005 | Payment retry after initial failure | PAY-003 scenario; user retries | 1. Initial payment fails 2. User gets notification 3. User updates payment method 4. Retries | Payment succeeds on retry. Policy activated. |
| PAY-006 | Multiple payment failures | Card declined multiple times | 1. Payment fails 2. User retries 3. Fails again | System handles multiple failures gracefully. User continues to be notified. Policy remains in pending state. |
| PAY-007 | User not informed of failed payment during offline flow | Payment fails; offline flow context | User does not receive immediate notification of payment failure during offline queue. Must wait for IPF. | Matches PRD: "Users will not be informed about failed payment and will need to retry payment after we receive IPF." |
| PAY-008 | Payment charged correctly for premium from static rate sheet (no mismatch) | Offline premium matches TS premium | Payment amount matches the premium quoted during offline flow. | Correct amount charged. No discrepancy. |
| PAY-009 | Payment amount recalculated due to premium mismatch | Offline premium != TS premium | 1. Premium mismatch detected 2. Policy closed (P0) or reconfirmation email sent (P1) | Payment NOT charged for mismatched premium. If P1, user reconfirms new premium and submits new payment. |
| PAY-010 | Zero-dollar initial payment (if applicable) | Product or promo allows $0 first payment | 1. User completes offline flow 2. $0 payment info stored 3. API recovers | Handled correctly. No charge attempted. Policy proceeds based on product rules. |

---

## 7. Premium / Coverage Mismatch Scenarios

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| MIS-001 | No premium change between offline and TS submission | Static rate sheet premium = TS API premium | 1. App submitted offline 2. API recovers 3. TS fetch quotes returns same premium | App submitted to TS normally. No mismatch handling needed. |
| MIS-002 | Premium increased between offline quote and TS submission (P0) | TS rate increased since rate sheet was last updated | 1. App submitted offline with old premium 2. API recovers 3. TS returns higher premium | Policy CLOSED. Lifecycle email sent to agent and client to reapply with updated premium. |
| MIS-003 | Premium decreased between offline quote and TS submission | TS rate decreased | 1. App submitted offline with higher premium 2. API recovers 3. TS returns lower premium | Determine system behavior. Option: submit with lower premium (user benefits). Or: flag mismatch and close/reconfirm. |
| MIS-004 | Premium mismatch - P1 flow (reconfirmation) | P1 feature enabled | 1. Premium mismatch detected 2. Lifecycle email sent 3. User lands on final look 4. User sees updated premium 5. User reconfirms 6. User re-signs and submits | App submitted with correct updated premium. |
| MIS-005 | Coverage amount available at TS is less than selected offline | User selected $500K offline; TS only allows $250K | 1. App submitted offline 2. API recovers 3. Available coverage < selected coverage | Policy closed. User informed to reapply with available coverage (per prior coverage rules). |
| MIS-006 | Rate sheet not updated for 60+ days | Stale rate sheet | 1. Multiple applications submitted offline over 60 days 2. API recovers | High likelihood of premium mismatches. All affected policies closed with reapply emails. |

---

## 8. Lifecycle Email Scenarios

| TC ID | Scenario | Preconditions | Expected Email | Recipients |
|-------|----------|---------------|----------------|------------|
| LCE-001 | Declined due to IDV (post offline submission) | IDV check fails on TS recovery | Decline email with reason: "Declined due to IDV" | Client |
| LCE-002 | Declined due to prior coverage with TS | Prior coverage conflict | Decline email with reason: "Declined due to prior coverage with TS" | Client |
| LCE-003 | Declined due to prior declines with TS | Prior decline detected | Decline email with reason: "Declined due to prior declines with TS" | Client |
| LCE-004 | UW declined | Underwriting decline | Decline email with reason: "UW declined" | Client |
| LCE-005 | Approved and activated post offline submission | All checks pass; policy activated | Activation email + policy docs shared by TS | Client |
| LCE-006 | Policy closed due to premium mismatch (P0) | Premium delta between Ethos and TS | Email to reapply | Agent AND Client |
| LCE-007 | Policy closed due to coverage mismatch | Selected coverage > available | Email to reapply with available coverage | Agent AND Client |
| LCE-008 | Policy closed due to age change | User's age changed between submissions | Email to reapply | Agent AND Client |
| LCE-009 | Premium reconfirmation email (P1) | Premium mismatch; P1 flow | Email with link to final look for reconfirmation | Agent AND Client |
| LCE-010 | No email for in-progress pending decision (existing behavior) | App in pending decision (In Review) | No email sent while in pending decision status (per existing behavior) | N/A |
| LCE-011 | Multiple decline reasons - single email or multiple? | User has IDV fail + prior decline | Verify whether one consolidated email or separate emails are sent | Client |
| LCE-012 | Bad actor decline email | Bad actor detected on submission | Decline email with appropriate reason | Client |

---

## 9. Policy Status Scenarios

| TC ID | Scenario | Preconditions | Expected Status on Member Portal & Policy Admin |
|-------|----------|---------------|------------------------------------------------|
| STA-001 | Application submitted in offline flow | App queued, not yet submitted to TS | Status: "In Review" |
| STA-002 | Application submitted to TS, pending UW decision | Submitted to TS; awaiting UW | Status: Updated per TS response (e.g., "Pending Decision") |
| STA-003 | Application approved and activated | TS approves and activates | Status: "Active" or "Issued" |
| STA-004 | Application declined post offline submission | TS declines (any reason) | Status: "Declined" or "Closed" |
| STA-005 | Application closed due to premium mismatch | Premium mismatch on submission | Status: "Closed" |
| STA-006 | Application closed due to age change | Age changed between submissions | Status: "Closed" |
| STA-007 | User checks status during offline queue period | App queued; API still down | Status: "In Review" (no change until TS submission) |
| STA-008 | Agent checks policy status in Policy Admin during offline queue | Same as STA-007 from agent perspective | Status: "In Review" |

---

## 10. Future Dating Scenarios

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| FUT-001 | User selects future date 4+ days out in offline flow | API down; offline future dating logic used | 1. User on final look 2. Future date options shown (excluding next 3 days) 3. User selects Day+4 | Future date of Day+4 accepted. Restriction of 3 days prevents scenarios where decision arrives after selected date. |
| FUT-002 | User tries to select future date within 3 days (offline) | API down | 1. User on final look 2. Tries to select Day+1 | Selection NOT allowed. Only dates 4+ days out available. |
| FUT-003 | User selects future date in offline flow; API recovers quickly | API recovers within 1 day | 1. User selected Day+5 2. API recovers Day+1 3. App submitted to TS | Future date of Day+5 is still valid. Submitted with original future date. |
| FUT-004 | User selects future date in offline flow; API recovers after selected date | API recovers after the selected future date has passed | 1. User selected Day+5 2. API recovers Day+7 3. Future date has passed | Future date is in the past. Policy may need to be closed or future date adjusted. Lifecycle email sent. |
| FUT-005 | Future dating comparison: offline logic vs TS API dates | Verify offline logic matches TS behavior | Compare dates offered in offline mode vs dates TS would offer | Dates should be consistent (minus the 3-day restriction buffer). |

---

## 11. Analytics & Tracking Scenarios

| TC ID | Scenario | Preconditions | Expected Result |
|-------|----------|---------------|-----------------|
| ANA-001 | Offline submit flow flag is set on queued policy | Policy goes through offline flow | Policy has a flag/attribute identifying it as offline submit flow. |
| ANA-002 | Count of policies in offline submit flow is tracked | Multiple policies queued | Metric: "# and % of policies that go in offline submit flow" is accurately tracked. |
| ANA-003 | Declined policies during submission are tracked with split | Policies declined for various reasons | Metric: "% policies declined during submission" is tracked, split by IDV, prior decline, prior coverage, UW declines. |
| ANA-004 | Activated policies via offline submit are tracked | Policies activated after offline submit | Metric: "# and % of policies activated via offline submit flow" is tracked. |
| ANA-005 | CAGB of offline submit policies is tracked | Revenue tracking | Metric: "CAGB of policies submitted via offline submit and % of total CAGB" is tracked. |
| ANA-006 | Policy created to submission metric tracked for offline policies | Guardrail metric | Time from policy creation to TS submission is tracked (may be longer due to offline queue). |
| ANA-007 | Interview completed to submission metric tracked | Guardrail metric | Time from interview completion to TS submission is tracked. |
| ANA-008 | Persistency metric tracked for offline policies | Guardrail metric | Persistency rate for policies that went through offline submit flow is tracked and compared to online flow. |

---

## 12. Cross-Channel Scenarios (AA & DTC)

| TC ID | Scenario | Channel | Preconditions | Expected Result |
|-------|----------|---------|---------------|-----------------|
| CHA-001 | Agent-assisted TS Term application in offline flow | AA | Agent routes app to TS Term; API down | Offline flow triggered. Agent and client both receive appropriate emails. Agent sees "In Review" in Policy Admin. |
| CHA-002 | DTC TS Term application in offline flow | DTC | User applies directly; API down | Offline flow triggered. User sees "In Review" on Member Portal. |
| CHA-003 | Agent-assisted GAWL application in offline flow | AA | Agent routes to GAWL; API down | Offline flow works for GAWL product via AA channel. |
| CHA-004 | DTC GAWL application in offline flow | DTC | User applies directly for GAWL; API down | Offline flow works for GAWL via DTC channel. |
| CHA-005 | Agent-assisted TAWL application in offline flow | AA | Agent routes to TAWL; API down | Offline flow works for TAWL via AA channel. |
| CHA-006 | DTC TAWL application in offline flow | DTC | User applies for TAWL; API down | Offline flow works for TAWL via DTC channel. |
| CHA-007 | Agent routes app via dedicated TS tile; API down | AA | Agent uses dedicated TS tile on agent portal | Offline flow triggered from tile routing. Same behavior as standard offline flow. |

---

## 13. Document / E-Sign Scenarios

| TC ID | Scenario | Preconditions | Steps | Expected Result |
|-------|----------|---------------|-------|-----------------|
| DOC-001 | Unsigned documents created in offline flow | API down; user at final look | 1. Documents generated using PII and interview data 2. Documents shown to user unsigned | Documents correctly reflect user's PII, interview responses, selected coverage, beneficiary, and premium from static rate sheet. |
| DOC-002 | E-sign consent captured in offline flow | API down; user signs | 1. User reviews documents 2. User provides e-sign consent | E-sign consent stored offline. Submitted to TS when API recovers. |
| DOC-003 | Documents regenerated after API recovery (premium mismatch - P1) | Premium mismatch; P1 reconfirmation flow | 1. API recovers 2. Premium mismatch detected 3. User redirected to final look 4. New documents with updated premium | Documents reflect the updated premium. User re-signs. |
| DOC-004 | Documents match between offline-generated and TS-generated (no mismatch) | All data matches | 1. App submitted to TS 2. Policy activated 3. TS generates policy docs | TS-generated policy docs match the information from the offline application. |

---

## Summary Matrix

| User Type | Online Flow | Offline Flow (API Down) | Resume After API Online | Key Risks |
|-----------|-------------|------------------------|------------------------|-----------|
| **General (New) User** | Standard happy path | Full offline flow; queued | Transition to online; revalidate | Premium mismatch, age change |
| **Returning User (Prior Coverage)** | Coverage limits enforced upfront | Coverage selected without validation | Coverage validated on submission | Coverage exceeds available; policy closed |
| **Declined User (Prior Decline)** | Declined upfront | Completes full flow; declined post-submission | Declined on PII submission to TS | User experience (completes flow only to be declined later) |
| **Declined User (Bad Actor)** | Blocked upfront | Completes full flow; blocked post-submission | Blocked on PII submission to TS | Same as prior decline |
| **Declined User (IDV Failure)** | Failed upfront | Completes full flow; failed post-submission | Failed on PII submission to TS | Same as prior decline |
| **Declined User (UW Decline)** | Declined after interview | Pending decision; declined post-submission | Declined after interview submitted to TS | Payment not charged |
| **User Quits Mid-Interview** | N/A (online doesn't queue) | Progress saved; resumes offline | Transitions to online; all offline data submitted | Data consistency; person research on resume |
| **DOB Edge Cases** | Age validated in real-time | Age not validated until TS submission | Age validated; mismatch = policy closed | Age change during queue; leap year; boundary ages |

---

## Test Data Requirements

### DOB Test Data Matrix

| Test Category | DOB Value | Expected Age (Feb 10, 2026) | Product Eligibility | Notes |
|---------------|-----------|---------------------------|---------------------|-------|
| Min age TS Term | Feb 10, 2008 | 18 | TS Term: Yes | Exact minimum boundary |
| Min age - 1 day | Feb 11, 2008 | 17 (turns 18 tomorrow) | TS Term: No | Below minimum |
| Max age TS Term | Feb 10, 1951 | 75 | TS Term: Yes (if max=75) | Exact maximum boundary |
| Max age + 1 day | Feb 9, 1951 | 75 (turned 75 yesterday) | TS Term: Check | One day past max |
| Leap year birthday | Feb 29, 1996 | 29 (turns 30 on Feb 29, 2026) | Check per product | Leap year edge case |
| Age change scenario | Feb 11, 1981 | 44 (turns 45 tomorrow) | All products | Birthday during offline queue |
| Jan 1 boundary | Jan 1, 2001 | 25 | All products | Year boundary |
| Dec 31 boundary | Dec 31, 2000 | 25 | All products | Year-end boundary |
| Mid-range age | Jun 15, 1986 | 39 | All products | Standard mid-range |
| Senior boundary | Feb 10, 1961 | 65 | Check per product | Common senior boundary |
| Young adult | Feb 10, 2001 | 25 | All products | Young adult range |
| Middle aged | Feb 10, 1976 | 50 | All products | Middle-age premium band |
| Near retirement | Feb 10, 1966 | 60 | Check per product | Near retirement boundary |

### User Profile Test Data

| Profile | Prior Decline | Prior Coverage | Bad Actor | IDV Status | Notes |
|---------|--------------|----------------|-----------|------------|-------|
| Clean new user | No | No | No | Pass | Happy path |
| Prior decline user | Yes | No | No | Pass | Decline detected on TS submission |
| Prior coverage user - within limits | No | $100K existing | No | Pass | Can add up to remaining limit |
| Prior coverage user - at max | No | $500K (max) | No | Pass | No additional coverage available |
| Bad actor | No | No | Yes | Pass | Blocked on TS submission |
| IDV failure user | No | No | No | Fail | Declined on TS submission |
| UW decline candidate | No | No | No | Pass | Interview answers trigger UW decline |
| Multiple flags | Yes | Yes | No | Fail | Multiple decline reasons |
| Borderline IDV | No | No | No | Borderline | May pass or fail depending on timing |

---

## Appendix: Error Codes Tested

| Error Code | API | Trigger Condition | Expected Behavior |
|------------|-----|-------------------|-------------------|
| 503 | Create API | Service Unavailable | Offline fallback triggered |
| 504 | Create API | Gateway Timeout | Offline fallback triggered |
| 500 | Create API | Internal Server Error | Offline fallback triggered |
| 503 | Update API | Service Unavailable | Data stored offline; manageable |
| 504 | Update API | Gateway Timeout | Data stored offline; manageable |
| 500 | Update API | Internal Server Error | Data stored offline; manageable |
| 503 | Submit API | Service Unavailable | Application queued |
| 504 | Submit API | Gateway Timeout | Application queued |
| 500 | Submit API | Internal Server Error | Application queued |

---

*End of Test Scenarios Document*
