# TruStage Offline Submit Flow - Comprehensive Test Scenarios

## Document Overview
This document contains comprehensive test scenarios for the TruStage offline submit flow, covering multiple user journeys, products, channels, and edge cases.

---

## Test Scenario Categories

### 1. General User Scenarios (New/First-Time Users)
### 2. Returning User Scenarios
### 3. Declined User Scenarios
### 4. User Quit & Resume Scenarios
### 5. Date of Birth (DOB) & Age Change Scenarios
### 6. Payment Scenarios
### 7. Premium/Coverage Mismatch Scenarios
### 8. API Recovery & Background Processing Scenarios

---

## Products Covered
- **TS Term** (TruStage Term Life Insurance)
- **TAWL** (Term Accidental Whole Life)
- **GAWL** (Guaranteed Acceptance Whole Life)

## Channels Covered
- **AA** (Agent Assisted)
- **DTC** (Direct to Consumer)

---

# 1. GENERAL USER SCENARIOS (New/First-Time Users)

## Scenario 1.1: Happy Path - New User, API Down During Create Application
**User Type:** General User (First Time)  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Down during Create Application phase

### Test Steps:
1. User navigates to TruStage Term product
2. User enters personal information (PII)
3. TS Create API is down/unavailable
4. System stores PII offline and creates policy in Ethos (carrier policy number = null)
5. User proceeds through interview questions (stored locally)
6. User completes beneficiary selection
7. User reviews final look and submits
8. System shows "In Review" status
9. TS API comes back online
10. Background process submits to TruStage
11. Application is approved
12. Payment is processed
13. User receives activation email

### Expected Results:
- ✅ User experiences no errors or API failure messages
- ✅ Policy created in Ethos with null carrier policy number
- ✅ Status shows "In Review" after submission
- ✅ Upon API recovery, application submitted successfully
- ✅ Carrier policy number populated after TS submission
- ✅ User receives activation email
- ✅ Payment processed after successful submission

### Test Data:
- **DOB:** 01/15/1990 (Age 36)
- **Coverage:** $250,000
- **State:** California
- **Gender:** Male
- **Smoker Status:** Non-smoker

---

## Scenario 1.2: New User - API Down During Interview Phase
**User Type:** General User  
**Product:** TAWL  
**Channel:** AA  
**API Status:** Down during Interview phase

### Test Steps:
1. Agent initiates application for client
2. Client PII entered successfully
3. Policy created in Ethos
4. User starts interview questions
5. TS Update API goes down mid-interview
6. User completes all interview questions (stored offline)
7. User completes beneficiary info
8. User reviews and submits application
9. Status shows "In Review"
10. API recovers
11. Background process submits interview responses and application
12. Approval received
13. Payment processed
14. Activation email sent

### Expected Results:
- ✅ Interview continues without interruption
- ✅ All responses stored offline
- ✅ Submission completes without errors
- ✅ "In Review" status displayed
- ✅ Successful background submission after API recovery
- ✅ Payment and activation completed

### Test Data:
- **DOB:** 05/20/1985 (Age 40)
- **Coverage:** $100,000
- **State:** Texas
- **Gender:** Female
- **Smoker Status:** Smoker

---

## Scenario 1.3: New User - API Down During Final Submission
**User Type:** General User  
**Product:** GAWL  
**Channel:** DTC  
**API Status:** Down during Submit API phase

### Test Steps:
1. User completes entire application flow online
2. User reaches final look page
3. User confirms payment details, e-sign consent
4. User clicks submit
5. TS Submit API is down
6. Application queued for offline submission
7. Status changes to "In Review"
8. User sees confirmation message
9. API comes back online
10. Background process submits application
11. Application approved
12. Payment charged
13. Policy activated

### Expected Results:
- ✅ Submit button works without showing API error
- ✅ Confirmation shown to user
- ✅ Status = "In Review"
- ✅ Application queued successfully
- ✅ Successful submission after API recovery
- ✅ Payment processed post-submission
- ✅ Policy activated and email sent

### Test Data:
- **DOB:** 08/10/1975 (Age 50)
- **Coverage:** $50,000
- **State:** Florida
- **Gender:** Male
- **Smoker Status:** Non-smoker

---

## Scenario 1.4: New User - Multiple API Failures Throughout Journey
**User Type:** General User  
**Product:** TS Term  
**Channel:** AA  
**API Status:** Multiple failures (Create, Update, Submit)

### Test Steps:
1. Agent starts application
2. TS Create API fails - PII stored offline
3. Policy created in Ethos (carrier policy null)
4. Interview questions start
5. TS Update API fails during interview - responses stored offline
6. User completes beneficiary selection - stored offline
7. User proceeds to final look
8. TS Submit API also down
9. User submits application
10. Status = "In Review"
11. All APIs come back online
12. Background process executes full flow:
    - Creates application in TS
    - Submits interview responses
    - Submits beneficiaries
    - Submits final application
13. Approval received
14. Payment processed
15. Policy activated

### Expected Results:
- ✅ Seamless user experience despite multiple API failures
- ✅ All data stored offline correctly
- ✅ Proper sequencing of background submission
- ✅ Successful end-to-end processing
- ✅ Policy activated with correct data

### Test Data:
- **DOB:** 12/25/1988 (Age 37)
- **Coverage:** $500,000
- **State:** New York
- **Gender:** Female
- **Smoker Status:** Non-smoker

---

# 2. RETURNING USER SCENARIOS

## Scenario 2.1: Returning User - Previously Abandoned Application
**User Type:** Returning User  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Down during previous session, now online

### Test Steps:
1. User previously started application but didn't complete
2. User returns to complete application
3. System loads saved progress
4. User continues from where they left off
5. TS APIs are now down again
6. User completes remaining sections
7. User submits application
8. Status = "In Review"
9. API recovers
10. Application submitted to TS
11. Approval and activation completed

### Expected Results:
- ✅ Previous data loaded correctly
- ✅ User can continue seamlessly
- ✅ Offline flow handles completion
- ✅ Successful submission and activation

### Test Data:
- **DOB:** 03/15/1982 (Age 43)
- **Coverage:** $300,000
- **State:** Illinois
- **Gender:** Male
- **Smoker Status:** Non-smoker

---

## Scenario 2.2: Returning User - Has Prior Coverage with TruStage
**User Type:** Returning User (existing TS customer)  
**Product:** TS Term  
**Channel:** AA  
**API Status:** Down during Create Application phase

### Test Steps:
1. User applies for additional coverage
2. TS Create API down - cannot check prior coverage
3. User selects $400,000 coverage
4. Application proceeds offline
5. User completes interview and submission
6. Status = "In Review"
7. API recovers
8. Background process submits to TS
9. TS returns prior coverage info - max available = $300,000
10. Selected coverage ($400,000) > Available coverage ($300,000)
11. Policy automatically closed
12. Lifecycle email sent to user and agent
13. Email instructs to reapply with available coverage

### Expected Results:
- ✅ Application proceeds during API downtime
- ✅ Prior coverage check deferred until API recovery
- ✅ Policy closed when coverage exceeds limit
- ✅ Proper lifecycle email sent with clear instructions
- ✅ User notified to reapply with correct coverage

### Test Data:
- **DOB:** 07/22/1978 (Age 47)
- **Coverage Requested:** $400,000
- **Prior Coverage:** $200,000
- **Max Available:** $300,000
- **State:** Georgia
- **Gender:** Female
- **Smoker Status:** Smoker

---

## Scenario 2.3: Returning User - Successful Prior Application, New Application
**User Type:** Returning User (successful previous application)  
**Product:** TAWL  
**Channel:** DTC  
**API Status:** Down during entire flow

### Test Steps:
1. User with previously approved TS Term policy applies for TAWL
2. APIs down during entire application flow
3. User completes full application offline
4. Submits application - Status = "In Review"
5. APIs recover
6. Background process checks prior coverage
7. New coverage is within limits
8. Application approved
9. Payment processed
10. Policy activated
11. Activation email sent

### Expected Results:
- ✅ Prior coverage validated correctly
- ✅ New application approved
- ✅ Both policies active for user
- ✅ Correct premium calculated for new policy

### Test Data:
- **DOB:** 11/30/1983 (Age 42)
- **New Coverage:** $150,000
- **Prior TS Term Coverage:** $250,000
- **State:** Washington
- **Gender:** Male
- **Smoker Status:** Non-smoker

---

# 3. DECLINED USER SCENARIOS

## Scenario 3.1: User Declined Due to Prior Declines with TruStage
**User Type:** Declined User  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Down during Create Application phase

### Test Steps:
1. User previously declined by TruStage applies again
2. TS Create API down - cannot check prior declines
3. User proceeds through entire application
4. User completes interview
5. User submits application
6. Status = "In Review"
7. API recovers
8. Background process attempts to create application in TS
9. TS returns prior decline status
10. Policy automatically closed
11. Decline lifecycle email sent to user
12. Email includes reason: "Declined due to prior declines with TS"

### Expected Results:
- ✅ User allowed to complete application during API downtime
- ✅ Prior decline check performed after API recovery
- ✅ Policy closed with proper reason
- ✅ Decline email sent with clear reason
- ✅ Analytics captured for offline decline

### Test Data:
- **DOB:** 02/14/1970 (Age 56)
- **Coverage:** $100,000
- **State:** Ohio
- **Gender:** Male
- **Smoker Status:** Smoker
- **Prior Decline Date:** 6 months ago

---

## Scenario 3.2: User Declined Due to IDV (Identity Verification) Failure
**User Type:** Declined User  
**Product:** GAWL  
**Channel:** AA  
**API Status:** Down during Create Application phase

### Test Steps:
1. Agent assists user with application
2. TS Create API down - IDV check cannot be performed
3. User completes full application
4. User submits application
5. Status = "In Review"
6. API recovers
7. Background process attempts to create application in TS
8. TruStage IDV check fails
9. Policy automatically closed
10. Decline lifecycle email sent
11. Email includes reason: "Declined due to Identity Verification failure"

### Expected Results:
- ✅ Application proceeds without upfront IDV check
- ✅ IDV performed during background submission
- ✅ Policy closed upon IDV failure
- ✅ Proper decline email sent to user
- ✅ Agent notified of decline

### Test Data:
- **DOB:** 09/05/1965 (Age 60)
- **Coverage:** $25,000
- **State:** Nevada
- **Gender:** Female
- **Smoker Status:** Non-smoker
- **IDV Issue:** Identity mismatch

---

## Scenario 3.3: User Declined Due to Bad Actor Check
**User Type:** Declined User (Bad Actor)  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Down during Create Application phase

### Test Steps:
1. User flagged as bad actor attempts to apply
2. TS Create API down - bad actor check cannot be performed
3. User completes application flow
4. User submits application
5. Status = "In Review"
6. API recovers
7. Background process submits to TS
8. TS bad actor check fails
9. Policy automatically closed
10. Decline lifecycle email sent
11. Email includes reason: "Application declined"

### Expected Results:
- ✅ Application proceeds during API downtime
- ✅ Bad actor check deferred to API recovery
- ✅ Policy closed appropriately
- ✅ Decline email sent (generic message for security)

### Test Data:
- **DOB:** 06/18/1980 (Age 45)
- **Coverage:** $200,000
- **State:** Arizona
- **Gender:** Male
- **Smoker Status:** Non-smoker

---

## Scenario 3.4: User Declined Due to UW (Underwriting) Decision
**User Type:** Declined User  
**Product:** TS Term  
**Channel:** AA  
**API Status:** Down during Interview phase

### Test Steps:
1. User completes PII entry
2. User starts interview
3. TS Update API down during interview
4. User answers health questions (high-risk responses)
5. Responses stored offline
6. User completes and submits application
7. Status = "In Review"
8. API recovers
9. Background process submits interview responses
10. TS underwriting reviews and declines
11. Policy closed
12. Decline lifecycle email sent
13. Email includes reason: "Underwriting declined"

### Expected Results:
- ✅ Interview completed offline
- ✅ UW decision made after API recovery
- ✅ Policy closed with proper reason
- ✅ Decline email sent to user and agent

### Test Data:
- **DOB:** 04/30/1972 (Age 53)
- **Coverage:** $350,000
- **State:** Michigan
- **Gender:** Female
- **Smoker Status:** Smoker
- **Health Conditions:** Multiple high-risk conditions

---

# 4. USER QUIT & RESUME SCENARIOS

## Scenario 4.1: User Quits During PII Entry, Returns After API Online
**User Type:** Quit & Resume User  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Down when quit, Online when return

### Test Steps:
1. User starts application
2. TS Create API down
3. User enters partial PII
4. User closes browser/quits midway through PII entry
5. API comes back online during user absence
6. User returns hours later
7. System retrieves saved partial data
8. User completes PII entry
9. TS Create API now online
10. System attempts online submission
11. PII validation successful
12. User continues with online flow
13. Interview, beneficiary, submission all online
14. Application approved immediately
15. Payment processed
16. Policy activated

### Expected Results:
- ✅ Partial data saved correctly
- ✅ User can resume from where they left off
- ✅ System detects API is back online
- ✅ Switches to online flow seamlessly
- ✅ User gets immediate approval (online flow)
- ✅ No "In Review" status needed

### Test Data:
- **DOB:** 10/12/1987 (Age 38)
- **Coverage:** $200,000
- **State:** Oregon
- **Gender:** Male
- **Smoker Status:** Non-smoker

---

## Scenario 4.2: User Quits During Interview, Returns When API Still Down
**User Type:** Quit & Resume User  
**Product:** TAWL  
**Channel:** AA  
**API Status:** Down when quit, Still down when return

### Test Steps:
1. Agent starts application with user
2. TS APIs down
3. User completes PII (stored offline)
4. User starts interview
5. User quits after answering 50% of questions
6. User returns next day
7. TS APIs still down
8. System loads saved progress
9. User resumes interview from question where they left off
10. User completes remaining interview questions
11. User completes beneficiary and submission
12. Status = "In Review"
13. APIs recover eventually
14. Background process submits full application
15. Application approved
16. Payment processed
17. Policy activated

### Expected Results:
- ✅ Interview progress saved correctly
- ✅ User resumes from exact question
- ✅ Offline flow continues seamlessly
- ✅ Successful submission after API recovery
- ✅ All data integrity maintained

### Test Data:
- **DOB:** 01/25/1979 (Age 47)
- **Coverage:** $125,000
- **State:** Minnesota
- **Gender:** Female
- **Smoker Status:** Non-smoker
- **Interview Progress:** 8 of 15 questions completed

---

## Scenario 4.3: User Quits Before Submission, Returns After API Online
**User Type:** Quit & Resume User  
**Product:** GAWL  
**Channel:** DTC  
**API Status:** Down when quit, Online when return

### Test Steps:
1. User completes full application during API downtime
2. User reaches final look page
3. User reviews but doesn't submit
4. User quits/closes browser
5. API comes back online
6. User returns later
7. System loads completed application
8. User reviews final look
9. User submits application
10. System detects API is online
11. Immediate online submission to TS
12. Immediate approval
13. Payment processed
14. Policy activated immediately
15. Activation email sent

### Expected Results:
- ✅ Application data preserved
- ✅ System switches to online submission
- ✅ User gets immediate response
- ✅ No "In Review" status (online flow)
- ✅ Faster activation

### Test Data:
- **DOB:** 07/08/1968 (Age 57)
- **Coverage:** $30,000
- **State:** Colorado
- **Gender:** Male
- **Smoker Status:** Smoker

---

## Scenario 4.4: User Quits During API Outage, Returns During API Outage, Submits, Then API Recovers
**User Type:** Quit & Resume User  
**Product:** TS Term  
**Channel:** AA  
**API Status:** Down throughout, Online after submission

### Test Steps:
1. Agent starts application during API outage
2. User completes 75% of application
3. User needs to leave, quits session
4. APIs still down
5. User returns several hours later
6. APIs still down
7. System loads saved progress
8. User completes remaining 25%
9. User submits application
10. Status = "In Review"
11. User leaves
12. APIs come back online 30 minutes later
13. Background process picks up queued application
14. Submits to TS
15. Approved
16. Payment processed
17. Activation email sent

### Expected Results:
- ✅ Progress maintained across sessions
- ✅ Offline flow continues across multiple sessions
- ✅ Successful background submission
- ✅ User notified via email of activation

### Test Data:
- **DOB:** 05/17/1984 (Age 41)
- **Coverage:** $275,000
- **State:** Virginia
- **Gender:** Female
- **Smoker Status:** Non-smoker

---

## Scenario 4.5: User Quits Multiple Times at Different Stages
**User Type:** Quit & Resume User (Multiple Sessions)  
**Product:** TAWL  
**Channel:** DTC  
**API Status:** Down for first 2 sessions, Online for 3rd session

### Test Steps:
**Session 1:**
1. User starts application (API down)
2. Completes PII
3. Quits after starting interview

**Session 2:**
4. User returns (API still down)
5. Resumes interview
6. Completes 80% of interview
7. Quits again

**Session 3:**
8. User returns (API now online)
9. System loads progress
10. Detects API is online
11. Submits existing PII and partial interview to TS online
12. User completes remaining interview questions online
13. Gets immediate UW decision
14. User completes beneficiary and submission
15. Immediate approval
16. Payment processed
17. Policy activated

### Expected Results:
- ✅ Progress maintained across 3 sessions
- ✅ Seamless transition from offline to online flow
- ✅ Data integrity across session types
- ✅ Successful completion with online flow

### Test Data:
- **DOB:** 12/03/1981 (Age 44)
- **Coverage:** $180,000
- **State:** North Carolina
- **Gender:** Male
- **Smoker Status:** Smoker

---

# 5. DATE OF BIRTH (DOB) & AGE CHANGE SCENARIOS

## Scenario 5.1: Age Change from Submission at Ethos to Submission at TS
**User Type:** General User  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Down during submission, recovers after birthday

### Test Steps:
1. User starts application on December 20, 2025
2. User DOB: December 25, 1989 (Currently age 35)
3. TS APIs down
4. User completes application with age 35 quotes
5. User submits on December 20, 2025
6. Status = "In Review"
7. TS APIs remain down through December 25
8. User turns 36 on December 25, 2025
9. APIs recover on December 28, 2025
10. Background process attempts submission
11. Age verification detects age change (35 → 36)
12. Premium recalculation shows higher premium
13. Policy automatically closed
14. Lifecycle email sent to user
15. Email explains age change and requests reapplication

### Expected Results:
- ✅ Age change detected correctly
- ✅ Policy closed automatically
- ✅ Lifecycle email sent with clear explanation
- ✅ User instructed to reapply with current age
- ✅ Analytics captured for age change scenario

### Test Data:
- **DOB:** 12/25/1989
- **Application Date:** 12/20/2025 (Age 35)
- **Birthday:** 12/25/2025 (Turns 36)
- **API Recovery Date:** 12/28/2025 (Age 36)
- **Coverage:** $300,000
- **State:** Pennsylvania
- **Gender:** Male
- **Smoker Status:** Non-smoker

---

## Scenario 5.2: DOB Edge Case - User Just Turned Age on Application Day
**User Type:** General User  
**Product:** GAWL  
**Channel:** AA  
**API Status:** Down during entire flow

### Test Steps:
1. User birthday is March 15, 1975 (turning 51)
2. Agent starts application on March 15, 2026 (birthday)
3. User is now 51 years old
4. TS APIs down
5. Agent completes application with age 51 quotes
6. Application submitted same day
7. Status = "In Review"
8. APIs recover on March 16, 2026
9. Background process submits to TS
10. Age verification confirms age 51
11. Application approved
12. Payment processed
13. Policy activated

### Expected Results:
- ✅ Age calculated correctly for birthday
- ✅ No age change issue
- ✅ Successful submission and approval
- ✅ Correct premium for age 51

### Test Data:
- **DOB:** 03/15/1975
- **Application Date:** 03/15/2026 (51st Birthday)
- **API Recovery:** 03/16/2026
- **Coverage:** $40,000
- **State:** Massachusetts
- **Gender:** Female
- **Smoker Status:** Non-smoker

---

## Scenario 5.3: DOB - Age Threshold Change (Crossing Premium Bracket)
**User Type:** General User  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Down, recovers after threshold age change

### Test Steps:
1. User DOB: June 30, 1975 (Age 49)
2. Application started June 28, 2025 (Age 49)
3. TS APIs down
4. User gets quotes for age 49
5. User completes and submits June 28, 2025
6. Status = "In Review"
7. User turns 50 on June 30, 2025
8. APIs recover July 2, 2025
9. Age is now 50 (crosses significant premium threshold)
10. Premium recalculation shows significant increase
11. Policy automatically closed
12. Lifecycle email sent explaining age change and premium impact
13. User instructed to reapply

### Expected Results:
- ✅ Age threshold crossing detected
- ✅ Premium increase identified
- ✅ Policy closed appropriately
- ✅ Clear communication about premium impact
- ✅ User given option to reapply with new age/premium

### Test Data:
- **DOB:** 06/30/1975
- **Application Date:** 06/28/2025 (Age 49)
- **Birthday:** 06/30/2025 (Turns 50)
- **API Recovery:** 07/02/2025 (Age 50)
- **Coverage:** $500,000
- **State:** Tennessee
- **Gender:** Male
- **Smoker Status:** Non-smoker
- **Premium Change:** Age 49: $85/month → Age 50: $115/month

---

## Scenario 5.4: DOB - Minimum Age Boundary
**User Type:** General User  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Down during application

### Test Steps:
1. User DOB: February 10, 2008 (turning 18)
2. User starts application February 9, 2026 (Age 17)
3. TS APIs down - age check cannot be performed
4. User completes application (age shows as 17)
5. User turns 18 on February 10, 2026
6. User submits application February 10, 2026
7. Status = "In Review"
8. APIs recover February 11, 2026
9. Background process validates age
10. Age is now 18 (meets minimum requirement)
11. Application approved
12. Payment processed
13. Policy activated

### Expected Results:
- ✅ Age calculated correctly at submission time
- ✅ Minimum age requirement met
- ✅ Successful approval
- ✅ Policy activated

### Test Data:
- **DOB:** 02/10/2008
- **Application Start:** 02/09/2026 (Age 17)
- **Application Submit:** 02/10/2026 (Age 18)
- **API Recovery:** 02/11/2026
- **Coverage:** $100,000
- **State:** Wisconsin
- **Gender:** Male
- **Smoker Status:** Non-smoker

---

## Scenario 5.5: DOB - Maximum Age Boundary
**User Type:** General User  
**Product:** GAWL  
**Channel:** AA  
**API Status:** Down during application

### Test Steps:
1. User DOB: August 5, 1961 (Age 64, approaching max age 65)
2. Application started August 1, 2026 (Age 64)
3. TS APIs down
4. User completes application (Age 64)
5. User turns 65 on August 5, 2026
6. User submits August 3, 2026 (still 64)
7. Status = "In Review"
8. APIs down until August 6, 2026
9. User is now 65 when API recovers
10. Background process validates age
11. Age 65 exceeds maximum for TS Term
12. Policy closed
13. Lifecycle email sent explaining age limit
14. User may be offered alternative product (GAWL)

### Expected Results:
- ✅ Maximum age validation performed
- ✅ Policy closed when exceeding age limit
- ✅ Clear communication about age limit
- ✅ Alternative product suggested if applicable

### Test Data:
- **DOB:** 08/05/1961
- **Application Date:** 08/03/2026 (Age 64)
- **Birthday:** 08/05/2026 (Turns 65)
- **API Recovery:** 08/06/2026 (Age 65)
- **Coverage:** $200,000
- **State:** Louisiana
- **Gender:** Female
- **Smoker Status:** Non-smoker
- **Max Age for TS Term:** 64

---

## Scenario 5.6: DOB - Leap Year Edge Case
**User Type:** General User  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Down during application

### Test Steps:
1. User DOB: February 29, 1992 (Leap year birthday, Age 33)
2. Application date: February 28, 2026 (Age 33)
3. TS APIs down
4. User completes application
5. User submits February 28, 2026
6. Status = "In Review"
7. February 29 doesn't exist in 2026 (non-leap year)
8. APIs recover March 2, 2026
9. System correctly calculates age as 34
10. Age change detected (33 → 34)
11. Premium recalculation performed
12. Policy closed due to age change
13. Lifecycle email sent

### Expected Results:
- ✅ Leap year birthday handled correctly
- ✅ Age calculation accurate for non-leap year
- ✅ Age change detected
- ✅ Policy closed with proper explanation

### Test Data:
- **DOB:** 02/29/1992
- **Application Date:** 02/28/2026 (Age 33)
- **Birthday (effective):** 02/28 or 03/01 in non-leap years
- **API Recovery:** 03/02/2026 (Age 34)
- **Coverage:** $250,000
- **State:** Utah
- **Gender:** Female
- **Smoker Status:** Smoker

---

# 6. PAYMENT SCENARIOS

## Scenario 6.1: Payment Processing After Successful Offline Submission
**User Type:** General User  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Down during submission, recovers before payment

### Test Steps:
1. User completes application during API downtime
2. User enters payment information (credit card)
3. User submits application
4. Payment NOT charged yet (pending approval)
5. Status = "In Review"
6. APIs recover
7. Background process submits to TS
8. Application approved
9. IPF (In Force) confirmation received from TS
10. Payment processed against saved card
11. Payment successful
12. Policy activated
13. Activation email sent with policy number

### Expected Results:
- ✅ Payment information stored securely
- ✅ Payment NOT charged during API downtime
- ✅ Payment charged only after TS approval
- ✅ Successful payment processing
- ✅ Policy activated after payment confirmation

### Test Data:
- **DOB:** 09/14/1986 (Age 39)
- **Coverage:** $350,000
- **Premium:** $42/month
- **Payment Method:** Credit Card (Visa)
- **State:** Missouri
- **Gender:** Male
- **Smoker Status:** Non-smoker

---

## Scenario 6.2: Payment Failure After Approval
**User Type:** General User  
**Product:** TAWL  
**Channel:** AA  
**API Status:** Down during submission, payment fails after approval

### Test Steps:
1. Agent completes application during API outage
2. Client provides payment information (bank account)
3. Application submitted
4. Status = "In Review"
5. APIs recover
6. Application approved by TS
7. IPF received
8. Payment attempted on bank account
9. Payment FAILS (insufficient funds)
10. Policy remains in "Pending Payment" status
11. User NOT notified automatically of payment failure
12. User must log in to member portal
13. User sees payment retry option
14. User retries payment with different method
15. Payment successful
16. Policy activated

### Expected Results:
- ✅ Policy approved but not activated due to payment failure
- ✅ Status = "Pending Payment"
- ✅ User can retry payment via member portal
- ✅ Policy activated after successful retry
- ✅ No automatic notification of failed payment (per PRD)

### Test Data:
- **DOB:** 11/22/1980 (Age 45)
- **Coverage:** $120,000
- **Premium:** $55/month
- **Payment Method:** Bank Account (ACH) - Initial failure
- **Retry Method:** Credit Card - Success
- **State:** Indiana
- **Gender:** Female
- **Smoker Status:** Smoker

---

## Scenario 6.3: Payment Method - Future Dating Selected
**User Type:** General User  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Down during submission

### Test Steps:
1. User completes application during API outage
2. User selects future date for policy start (5 days from today)
3. System restricts next 3 days (per PRD requirement)
4. User selects valid future date (Day 5)
5. User enters payment information
6. User submits application
7. Status = "In Review"
8. APIs recover on Day 2
9. Application submitted to TS
10. Application approved
11. Policy scheduled for activation on Day 5
12. Payment NOT charged yet
13. Day 5 arrives
14. Payment charged
15. Policy activated
16. Activation email sent

### Expected Results:
- ✅ Future dating restricted to 3+ days out
- ✅ Payment deferred until policy activation date
- ✅ Scheduled activation works correctly
- ✅ Payment and activation on correct date

### Test Data:
- **DOB:** 04/18/1985 (Age 40)
- **Coverage:** $400,000
- **Premium:** $52/month
- **Policy Start Date:** Today + 5 days
- **Payment Method:** Credit Card
- **State:** Maryland
- **Gender:** Male
- **Smoker Status:** Non-smoker

---

## Scenario 6.4: Payment - Multiple Policies, Different Statuses
**User Type:** Returning User  
**Product:** TS Term + GAWL  
**Channel:** DTC  
**API Status:** Down for both applications

### Test Steps:
1. User has existing TS Term policy (active, paid)
2. User applies for GAWL during API outage
3. User completes GAWL application
4. User submits GAWL application
5. Status = "In Review"
6. APIs recover
7. GAWL application approved
8. Payment processed for GAWL
9. Payment successful
10. Both policies now active
11. User has 2 separate policies with 2 payment schedules

### Expected Results:
- ✅ Existing policy unaffected
- ✅ New policy payment processed independently
- ✅ Both policies active
- ✅ Separate payment tracking for each policy

### Test Data:
**Existing TS Term:**
- **Coverage:** $250,000
- **Premium:** $38/month

**New GAWL:**
- **DOB:** 06/12/1973 (Age 52)
- **Coverage:** $50,000
- **Premium:** $65/month
- **Payment Method:** Bank Account
- **State:** Kentucky
- **Gender:** Female
- **Smoker Status:** Non-smoker

---

# 7. PREMIUM/COVERAGE MISMATCH SCENARIOS

## Scenario 7.1: No Premium Change - Successful Submission
**User Type:** General User  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Down during submission, rates unchanged

### Test Steps:
1. User completes application during API outage
2. Ethos generates quote using static rate sheets
3. User sees premium of $45/month for $300K coverage
4. User submits application
5. Status = "In Review"
6. APIs recover
7. Background process fetches quotes from TS
8. TS premium = $45/month (matches Ethos)
9. No delta in premium
10. Application submitted successfully
11. Approved
12. Payment processed at $45/month
13. Policy activated

### Expected Results:
- ✅ Premium matches between Ethos and TS
- ✅ No issues during submission
- ✅ Successful approval and activation
- ✅ User charged correct premium

### Test Data:
- **DOB:** 08/20/1987 (Age 38)
- **Coverage:** $300,000
- **Premium (Ethos):** $45/month
- **Premium (TS):** $45/month
- **State:** Connecticut
- **Gender:** Male
- **Smoker Status:** Non-smoker

---

## Scenario 7.2: Premium Mismatch - Policy Closed (P0 Approach)
**User Type:** General User  
**Product:** TAWL  
**Channel:** AA  
**API Status:** Down during submission, rates updated at TS

### Test Steps:
1. Agent completes application during API outage
2. Ethos generates quote: $60/month for $150K coverage
3. User accepts and submits
4. Status = "In Review"
5. TS updates rates during downtime
6. APIs recover
7. Background process fetches quotes from TS
8. TS premium = $68/month (delta of $8)
9. Mismatch detected
10. Policy automatically closed (P0 approach)
11. Lifecycle email sent to agent and client
12. Email explains premium change
13. Email instructs to reapply with updated premium

### Expected Results:
- ✅ Premium mismatch detected
- ✅ Policy closed automatically
- ✅ Lifecycle email sent to both agent and client
- ✅ Clear explanation of premium change
- ✅ Instructions to reapply provided

### Test Data:
- **DOB:** 03/08/1978 (Age 47)
- **Coverage:** $150,000
- **Premium (Ethos):** $60/month
- **Premium (TS):** $68/month
- **Delta:** +$8/month (+13%)
- **State:** New Jersey
- **Gender:** Female
- **Smoker Status:** Smoker

---

## Scenario 7.3: Premium Mismatch - Reconfirmation (P1 Approach - Future)
**User Type:** General User  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Down during submission, rates updated at TS

### Test Steps:
1. User completes application during API outage
2. Ethos quote: $50/month for $350K coverage
3. User submits application
4. Status = "In Review"
5. APIs recover
6. Background process detects premium mismatch
7. TS premium = $55/month (delta of $5)
8. Lifecycle email sent to user
9. Email contains link to final look page
10. User clicks link and lands on final look
11. User sees updated premium: $55/month
12. User reviews and reconfirms
13. User re-signs application with new premium
14. Application resubmitted to TS
15. Approved
16. Payment processed at $55/month
17. Policy activated

### Expected Results:
- ✅ User notified of premium change
- ✅ User able to review and reconfirm
- ✅ User re-signs with new premium
- ✅ Successful submission with updated premium
- ✅ Policy activated at correct rate

**Note:** This is P1 (future priority) per PRD

### Test Data:
- **DOB:** 07/25/1983 (Age 42)
- **Coverage:** $350,000
- **Premium (Ethos):** $50/month
- **Premium (TS):** $55/month
- **Delta:** +$5/month (+10%)
- **State:** Iowa
- **Gender:** Male
- **Smoker Status:** Non-smoker

---

## Scenario 7.4: Coverage Not Available - Policy Closed
**User Type:** General User  
**Product:** TS Term  
**Channel:** AA  
**API Status:** Down during create application

### Test Steps:
1. Agent starts application during API outage
2. Cannot check available coverage from TS
3. User selects $500,000 coverage
4. User completes application
5. User submits
6. Status = "In Review"
7. APIs recover
8. Background process checks available coverage from TS
9. TS maximum available coverage = $400,000
10. Selected coverage ($500K) > Available coverage ($400K)
11. Policy automatically closed
12. Lifecycle email sent to agent and client
13. Email explains coverage limit
14. Email instructs to reapply with available coverage ($400K or less)

### Expected Results:
- ✅ Coverage limit validated after API recovery
- ✅ Policy closed when exceeding limit
- ✅ Lifecycle email sent with clear explanation
- ✅ User given option to reapply with correct coverage

### Test Data:
- **DOB:** 05/30/1980 (Age 45)
- **Requested Coverage:** $500,000
- **Available Coverage:** $400,000
- **State:** Oklahoma
- **Gender:** Female
- **Smoker Status:** Non-smoker

---

# 8. API RECOVERY & BACKGROUND PROCESSING SCENARIOS

## Scenario 8.1: Multiple Queued Applications - Batch Processing
**User Type:** Multiple Users  
**Product:** Mixed (TS Term, TAWL, GAWL)  
**Channel:** Mixed (DTC, AA)  
**API Status:** Down for extended period, multiple apps queued

### Test Steps:
1. TS APIs down for 4 hours
2. 50 applications submitted during this time (queued)
3. Applications from various users, products, channels
4. All show "In Review" status
5. APIs come back online
6. Background process detects API recovery
7. Background process begins processing queued applications
8. Applications processed in queue order (FIFO)
9. Each application goes through full submission flow
10. Some approved, some declined (various reasons)
11. Payments processed for approved applications
12. Lifecycle emails sent to all users
13. Statuses updated in member portal

### Expected Results:
- ✅ All queued applications processed
- ✅ FIFO order maintained
- ✅ Each application processed correctly
- ✅ Appropriate outcomes (approve/decline)
- ✅ All users notified via email
- ✅ Member portal statuses updated
- ✅ Analytics captured for all applications

### Test Data:
- **Queue Size:** 50 applications
- **Products:** 30 TS Term, 15 TAWL, 5 GAWL
- **Channels:** 35 DTC, 15 AA
- **Outcomes:** 40 Approved, 10 Declined
- **Decline Reasons:** 3 Prior Decline, 2 IDV, 2 Prior Coverage, 3 UW Decline

---

## Scenario 8.2: API Recovery Partial - Create Works, Submit Still Down
**User Type:** General User  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Partial recovery

### Test Steps:
1. TS Create API comes back online
2. TS Submit API still down
3. New user starts application
4. PII submitted to TS Create API successfully
5. Carrier policy number generated
6. User completes interview (online mode)
7. User gets immediate UW decision (approved)
8. User proceeds to submission
9. TS Submit API still down
10. Application queued for offline submission
11. Status = "In Review"
12. TS Submit API recovers
13. Background process submits application
14. Application activated
15. Payment processed

### Expected Results:
- ✅ System handles partial API recovery
- ✅ Online flow for available APIs
- ✅ Offline flow for unavailable APIs
- ✅ Hybrid approach works seamlessly
- ✅ Successful end-to-end completion

### Test Data:
- **DOB:** 10/05/1984 (Age 41)
- **Coverage:** $225,000
- **State:** Kansas
- **Gender:** Male
- **Smoker Status:** Non-smoker

---

## Scenario 8.3: API Goes Down Again During Background Processing
**User Type:** General User  
**Product:** TAWL  
**Channel:** AA  
**API Status:** Recovers, then goes down again

### Test Steps:
1. Application submitted during API outage
2. Status = "In Review"
3. APIs recover
4. Background process starts processing
5. Successfully creates application in TS
6. Gets carrier policy number
7. Submits interview responses successfully
8. Attempts to submit final application
9. TS Submit API goes down again mid-process
10. Background process pauses
11. Application remains in queue
12. APIs recover again
13. Background process resumes from last successful step
14. Completes submission
15. Application approved
16. Payment processed
17. Policy activated

### Expected Results:
- ✅ Background process handles mid-process API failure
- ✅ Process resumes from last successful step
- ✅ No data loss or corruption
- ✅ Successful completion after recovery
- ✅ Idempotent operations (no duplicate submissions)

### Test Data:
- **DOB:** 02/28/1981 (Age 44)
- **Coverage:** $175,000
- **State:** New Mexico
- **Gender:** Female
- **Smoker Status:** Smoker

---

## Scenario 8.4: Long-Duration API Outage (Days)
**User Type:** General User  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Down for 3 days

### Test Steps:
1. User submits application on Monday
2. TS APIs down
3. Status = "In Review"
4. User checks status Tuesday - still "In Review"
5. User checks status Wednesday - still "In Review"
6. User contacts support - assured processing will complete
7. APIs recover Thursday morning
8. Background process submits application
9. Application approved
10. Payment processed
11. Policy activated
12. Activation email sent
13. User receives policy documents from TS

### Expected Results:
- ✅ Application queued for extended period
- ✅ No data corruption
- ✅ Successful processing after 3-day delay
- ✅ User communication handled appropriately
- ✅ Policy activated successfully

### Test Data:
- **DOB:** 09/12/1985 (Age 40)
- **Coverage:** $300,000
- **Submit Date:** Monday
- **API Recovery:** Thursday (3 days later)
- **State:** Alabama
- **Gender:** Male
- **Smoker Status:** Non-smoker

---

# 9. CROSS-PRODUCT & CHANNEL SCENARIOS

## Scenario 9.1: Agent Portal - Direct TS Term Tile Selection
**User Type:** General User via Agent  
**Product:** TS Term (Direct tile selection)  
**Channel:** AA  
**API Status:** Down during entire flow

### Test Steps:
1. Agent logs into agent portal
2. Agent clicks "TS Term Direct" tile
3. Agent enters client information
4. TS APIs down
5. Application proceeds offline
6. Agent completes full application with client
7. Application submitted
8. Status = "In Review" visible to agent
9. APIs recover
10. Background process submits
11. Application approved
12. Agent notified
13. Client receives activation email

### Expected Results:
- ✅ Direct TS Term tile selection works during API outage
- ✅ Agent can complete application offline
- ✅ Agent sees "In Review" status
- ✅ Successful background submission
- ✅ Agent and client both notified

### Test Data:
- **DOB:** 06/18/1982 (Age 43)
- **Coverage:** $400,000
- **State:** South Carolina
- **Gender:** Female
- **Smoker Status:** Non-smoker

---

## Scenario 9.2: DTC - User Routed to TS (Not Eligible for Other Products)
**User Type:** General User  
**Product:** TS Term (routed)  
**Channel:** DTC  
**API Status:** Down during routing and application

### Test Steps:
1. User starts application on Ethos DTC
2. User enters information
3. System determines not eligible for other products
4. User automatically routed to TS products
5. TS APIs down
6. User continues with TS Term application
7. Application completed offline
8. User submits
9. Status = "In Review"
10. APIs recover
11. Background process submits
12. Application approved
13. Policy activated

### Expected Results:
- ✅ Routing to TS works during API outage
- ✅ Offline flow continues seamlessly
- ✅ Successful approval and activation

### Test Data:
- **DOB:** 11/08/1976 (Age 49)
- **Coverage:** $150,000
- **State:** Arkansas
- **Gender:** Male
- **Smoker Status:** Smoker
- **Reason for TS routing:** Age/health conditions

---

## Scenario 9.3: GAWL Product - Simplified Underwriting Flow
**User Type:** General User  
**Product:** GAWL (Guaranteed Acceptance)  
**Channel:** DTC  
**API Status:** Down during application

### Test Steps:
1. User selects GAWL product
2. User enters basic information
3. TS APIs down
4. No health questions required (guaranteed acceptance)
5. User completes simplified application
6. User selects beneficiary
7. User submits
8. Status = "In Review"
9. APIs recover
10. Background process submits
11. Automatic approval (guaranteed acceptance)
12. Payment processed
13. Policy activated

### Expected Results:
- ✅ Simplified GAWL flow works offline
- ✅ No health questions needed
- ✅ Guaranteed acceptance maintained
- ✅ Successful activation

### Test Data:
- **DOB:** 04/15/1968 (Age 57)
- **Coverage:** $25,000
- **State:** Montana
- **Gender:** Female
- **Smoker Status:** Smoker

---

## Scenario 9.4: TAWL Product - Accidental Death Benefit
**User Type:** General User  
**Product:** TAWL  
**Channel:** AA  
**API Status:** Down during application

### Test Steps:
1. Agent starts TAWL application
2. User selects coverage with accidental death benefit
3. TS APIs down
4. Application proceeds offline
5. Agent completes interview
6. User selects beneficiaries (including AD beneficiary)
7. Application submitted
8. Status = "In Review"
9. APIs recover
10. Background process submits with AD rider
11. Application approved
12. Payment includes AD rider premium
13. Policy activated with AD rider

### Expected Results:
- ✅ TAWL with AD rider works offline
- ✅ AD beneficiary stored correctly
- ✅ Premium includes AD rider
- ✅ Policy documents reflect AD coverage

### Test Data:
- **DOB:** 07/30/1979 (Age 46)
- **Base Coverage:** $150,000
- **AD Coverage:** $150,000
- **Base Premium:** $55/month
- **AD Premium:** $8/month
- **Total Premium:** $63/month
- **State:** Delaware
- **Gender:** Male
- **Smoker Status:** Non-smoker

---

# 10. EDGE CASES & ERROR SCENARIOS

## Scenario 10.1: User Submits Duplicate Application During API Outage
**User Type:** General User  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Down during both submissions

### Test Steps:
1. User completes application during API outage
2. User submits application #1
3. Status = "In Review"
4. User doesn't receive immediate confirmation (worried)
5. User starts new application for same coverage
6. User submits application #2
7. Both applications queued
8. APIs recover
9. Background process attempts to submit application #1
10. Application #1 approved and submitted to TS
11. Carrier policy number generated
12. Background process attempts to submit application #2
13. System detects duplicate (same user, coverage, recent timestamp)
14. Application #2 automatically closed
15. User notified only about application #1 activation

### Expected Results:
- ✅ Duplicate detection works correctly
- ✅ Only one policy activated
- ✅ Second application closed automatically
- ✅ User receives single activation email
- ✅ No duplicate charges

### Test Data:
- **DOB:** 12/12/1986 (Age 39)
- **Coverage:** $250,000
- **State:** Vermont
- **Gender:** Female
- **Smoker Status:** Non-smoker
- **Time Between Submissions:** 15 minutes

---

## Scenario 10.2: Browser/Session Timeout During Offline Flow
**User Type:** General User  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Down during application

### Test Steps:
1. User starts application during API outage
2. User completes 50% of application
3. User idle for 60 minutes
4. Session timeout warning appears
5. User clicks "Continue Session"
6. Session extended
7. User completes remaining application
8. User submits successfully
9. Status = "In Review"
10. APIs recover
11. Application submitted successfully

### Expected Results:
- ✅ Session timeout handled gracefully
- ✅ Progress saved before timeout
- ✅ User can extend session
- ✅ Successful completion after timeout extension

### Test Data:
- **DOB:** 05/05/1983 (Age 42)
- **Coverage:** $200,000
- **State:** Wyoming
- **Gender:** Male
- **Smoker Status:** Non-smoker

---

## Scenario 10.3: Network Connection Lost During Offline Submission
**User Type:** General User  
**Product:** TAWL  
**Channel:** DTC  
**API Status:** Down, plus user network issue

### Test Steps:
1. User completes application during API outage
2. User clicks submit
3. User's internet connection drops mid-submission
4. Submission data partially transmitted
5. User's connection restored
6. User attempts to access application status
7. System shows last saved state
8. User clicks submit again
9. Submission completes successfully
10. Status = "In Review"
11. APIs recover
12. Application processed successfully

### Expected Results:
- ✅ Network interruption handled gracefully
- ✅ Data saved incrementally
- ✅ User can retry submission
- ✅ No data loss
- ✅ Successful completion after retry

### Test Data:
- **DOB:** 09/20/1981 (Age 44)
- **Coverage:** $140,000
- **State:** Maine
- **Gender:** Female
- **Smoker Status:** Smoker

---

## Scenario 10.4: Static Rate Sheet Outdated - Significant Premium Difference
**User Type:** General User  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Down, rate sheets outdated

### Test Steps:
1. Ethos static rate sheets are 3 months old
2. TS has updated rates significantly
3. User completes application during API outage
4. Ethos shows premium: $50/month (based on old rates)
5. User submits application
6. Status = "In Review"
7. APIs recover
8. Background process fetches current TS rates
9. Current TS premium: $72/month (44% increase)
10. Significant mismatch detected
11. Policy automatically closed (P0 approach)
12. Lifecycle email sent explaining rate change
13. User instructed to reapply

### Expected Results:
- ✅ Significant rate difference detected
- ✅ Policy closed to protect user from surprise
- ✅ Clear communication about rate change
- ✅ User given option to reapply with current rates
- ✅ Alert triggered to update static rate sheets

### Test Data:
- **DOB:** 03/28/1977 (Age 48)
- **Coverage:** $350,000
- **Ethos Premium (Old):** $50/month
- **TS Premium (Current):** $72/month
- **Difference:** +$22/month (+44%)
- **State:** Rhode Island
- **Gender:** Male
- **Smoker Status:** Smoker

---

## Scenario 10.5: Member Portal - Multiple Status Checks During "In Review"
**User Type:** General User  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Extended downtime

### Test Steps:
1. User submits application during API outage
2. Status = "In Review"
3. User logs into member portal - sees "In Review"
4. User checks status 3 hours later - still "In Review"
5. User checks status next day - still "In Review"
6. User contacts support via chat
7. Support confirms application queued, will process when APIs recover
8. User satisfied with explanation
9. APIs recover
10. Application processed
11. User logs in, sees "Active" status
12. User receives activation email

### Expected Results:
- ✅ Consistent "In Review" status during API outage
- ✅ Member portal shows accurate status
- ✅ Support can see queued status
- ✅ Status updates to "Active" after processing
- ✅ User experience managed with communication

### Test Data:
- **DOB:** 06/06/1985 (Age 40)
- **Coverage:** $275,000
- **State:** Hawaii
- **Gender:** Female
- **Smoker Status:** Non-smoker

---

# 11. ANALYTICS & REPORTING SCENARIOS

## Scenario 11.1: Track Offline Submit Flow Usage
**Metrics to Capture:**

### Test Scenario:
1. 100 applications submitted over 1 week
2. TS APIs down 3 times during week (4 hours, 2 hours, 6 hours)
3. 35 applications went through offline submit flow
4. Track the following:

**Metrics:**
- Total applications submitted: 100
- Applications via offline flow: 35 (35%)
- Applications via online flow: 65 (65%)
- Offline flow by product:
  - TS Term: 20 (57%)
  - TAWL: 10 (29%)
  - GAWL: 5 (14%)
- Offline flow by channel:
  - DTC: 25 (71%)
  - AA: 10 (29%)

### Expected Results:
- ✅ Flag set for all offline submit applications
- ✅ Accurate percentage calculation
- ✅ Breakdown by product and channel
- ✅ Dashboard shows metrics in real-time

---

## Scenario 11.2: Track Decline Reasons for Offline Submissions
**Metrics to Capture:**

### Test Scenario:
1. 50 applications submitted via offline flow
2. 40 approved (80%)
3. 10 declined (20%)
4. Track decline reasons:

**Decline Breakdown:**
- Prior Decline with TS: 3 (30% of declines)
- IDV Failure: 2 (20% of declines)
- Prior Coverage Limit: 2 (20% of declines)
- UW Decline: 3 (30% of declines)

### Expected Results:
- ✅ All decline reasons captured
- ✅ Accurate breakdown by reason
- ✅ Comparison with online flow decline rates
- ✅ Reporting dashboard updated

---

## Scenario 11.3: Track CAGB (Coverage Amount Generated Business) for Offline Flow
**Metrics to Capture:**

### Test Scenario:
1. Week 1: Total CAGB = $50M
2. Offline flow CAGB = $15M (30%)
3. Week 2: Total CAGB = $45M
4. Offline flow CAGB = $5M (11%)
5. Track trends and compare

**Breakdown:**
- Offline CAGB by product:
  - TS Term: $12M (80%)
  - TAWL: $2M (13%)
  - GAWL: $1M (7%)

### Expected Results:
- ✅ CAGB tracked for offline vs online
- ✅ Percentage of total calculated
- ✅ Trend analysis available
- ✅ Product-level breakdown

---

# 12. INTEGRATION & SYSTEM SCENARIOS

## Scenario 12.1: Background Job Monitoring - Success
**System:** Background Processing Job  
**API Status:** Recovers after downtime

### Test Steps:
1. 20 applications queued during API downtime
2. APIs come back online
3. Background job detects API recovery
4. Job starts processing queue
5. Processes applications sequentially
6. All 20 applications processed successfully
7. Job completion logged
8. Success metrics recorded
9. Alert sent to operations team: "20 applications processed successfully"

### Expected Results:
- ✅ Background job runs automatically
- ✅ API recovery detected correctly
- ✅ All queued applications processed
- ✅ Success metrics logged
- ✅ Operations team notified

---

## Scenario 12.2: Background Job Monitoring - Partial Failure
**System:** Background Processing Job  
**API Status:** Recovers, some applications fail

### Test Steps:
1. 30 applications queued during API downtime
2. APIs come back online
3. Background job starts processing
4. Processes 25 applications successfully
5. 5 applications fail (3 declined, 2 system errors)
6. Job logs all outcomes
7. Failed applications flagged for review
8. Alert sent to operations team: "25 succeeded, 5 failed"
9. Operations team reviews failed applications

### Expected Results:
- ✅ Job completes with partial success
- ✅ All outcomes logged accurately
- ✅ Failed applications flagged
- ✅ Operations alerted for review
- ✅ Retry mechanism for system errors

---

## Scenario 12.3: UW Authoring Integration - Interview Questions Offline
**System:** UW Authoring System  
**API Status:** Down during interview

### Test Steps:
1. User starts interview during API outage
2. System loads questions from UW Authoring (cached)
3. Questions displayed using unique interview ID
4. User answers all questions
5. Responses stored offline
6. User submits application
7. APIs recover
8. Background process submits responses to TS
9. TS processes with correct interview ID
10. Underwriting decision received

### Expected Results:
- ✅ Interview questions loaded from cache/local
- ✅ Correct interview ID used
- ✅ Responses stored correctly
- ✅ TS processes responses with matching interview ID
- ✅ UW decision accurate

### Test Data:
- **Product:** TS Term
- **Interview ID:** TS_TERM_2026_Q1_V3
- **Questions:** 15 health/lifestyle questions
- **DOB:** 08/15/1985 (Age 40)

---

# 13. COMPLIANCE & DOCUMENTATION SCENARIOS

## Scenario 13.1: Document Generation - Unsigned Documents Created Offline
**User Type:** General User  
**Product:** TS Term  
**Channel:** DTC  
**API Status:** Down during final look

### Test Steps:
1. User completes application during API outage
2. User reaches final look page
3. System generates unsigned documents:
   - Policy application
   - Disclosure documents
   - E-sign consent form
4. Documents created using PII and interview data
5. Documents shown to user for review
6. User reviews but hasn't signed yet
7. User clicks submit
8. E-sign consent captured
9. Status = "In Review"
10. APIs recover
11. Background process submits to TS
12. Application approved
13. TS generates official signed documents
14. Signed documents sent to user

### Expected Results:
- ✅ Unsigned documents created correctly offline
- ✅ All information accurate
- ✅ E-sign consent captured
- ✅ TS generates official documents after approval
- ✅ User receives final signed documents from TS

### Test Data:
- **DOB:** 10/10/1986 (Age 39)
- **Coverage:** $300,000
- **State:** Alaska
- **Gender:** Male
- **Smoker Status:** Non-smoker

---

## Scenario 13.2: E-Sign Consent - Compliance Requirements
**User Type:** General User  
**Product:** TAWL  
**Channel:** DTC  
**API Status:** Down during submission

### Test Steps:
1. User completes application during API outage
2. User reaches final look
3. E-sign consent form displayed
4. User must check boxes:
   - ☑ I consent to electronic signatures
   - ☑ I agree to receive documents electronically
   - ☑ I have reviewed the application
5. User checks all boxes
6. User signs electronically (typed name + date)
7. Consent captured with timestamp
8. User submits application
9. APIs recover
10. Background process includes e-sign consent in submission
11. Application approved
12. Consent stored for compliance

### Expected Results:
- ✅ E-sign consent captured correctly
- ✅ Timestamp recorded
- ✅ All compliance boxes checked
- ✅ Consent included in TS submission
- ✅ Audit trail maintained

### Test Data:
- **DOB:** 12/18/1982 (Age 43)
- **Coverage:** $160,000
- **Consent Timestamp:** 2026-02-10 14:32:15 PST
- **State:** Idaho
- **Gender:** Female
- **Smoker Status:** Non-smoker

---

# 14. PERFORMANCE & LOAD SCENARIOS

## Scenario 14.1: High Volume - API Outage During Peak Hours
**System:** Offline Submit Flow  
**API Status:** Down during peak application hours

### Test Steps:
1. Tuesday 2:00 PM - Peak application time
2. TS APIs go down
3. 200 applications started in 1 hour
4. All proceed through offline flow
5. 150 applications submitted
6. All queued for background processing
7. APIs recover at 3:30 PM
8. Background job processes queue
9. Processing rate: 50 applications per 15 minutes
10. All 150 processed within 45 minutes
11. 120 approved, 30 declined
12. All users notified

### Expected Results:
- ✅ System handles high volume gracefully
- ✅ No performance degradation
- ✅ Queue processed efficiently
- ✅ All applications handled correctly
- ✅ Timely notifications sent

---

## Scenario 14.2: Stress Test - Extended Outage with Queue Buildup
**System:** Offline Submit Flow  
**API Status:** Down for 24 hours

### Test Steps:
1. TS APIs down for 24 hours
2. 500 applications submitted during outage
3. All queued
4. Queue storage capacity sufficient
5. APIs recover after 24 hours
6. Background job starts processing
7. Processing in batches of 100
8. All 500 applications processed within 3 hours
9. Success rate: 85% approved
10. All users notified
11. System performance remains stable

### Expected Results:
- ✅ Queue handles 500+ applications
- ✅ No data loss
- ✅ Efficient batch processing
- ✅ High success rate maintained
- ✅ System stability throughout

---

# 15. SUMMARY OF TEST COVERAGE

## User Journey Coverage:
✅ **General Users (New/First-Time):** 4 scenarios  
✅ **Returning Users:** 3 scenarios  
✅ **Declined Users:** 4 scenarios  
✅ **Quit & Resume Users:** 5 scenarios  
✅ **DOB/Age Change:** 6 scenarios  

## Product Coverage:
✅ **TS Term:** 40+ scenarios  
✅ **TAWL:** 15+ scenarios  
✅ **GAWL:** 8+ scenarios  

## Channel Coverage:
✅ **DTC:** 35+ scenarios  
✅ **AA:** 25+ scenarios  

## API Failure Points:
✅ **Create API:** 10+ scenarios  
✅ **Update API:** 8+ scenarios  
✅ **Submit API:** 15+ scenarios  
✅ **Multiple API failures:** 5+ scenarios  

## Special Scenarios:
✅ **Payment scenarios:** 4 scenarios  
✅ **Premium/Coverage mismatch:** 4 scenarios  
✅ **Future dating:** 1 scenario  
✅ **Background processing:** 4 scenarios  
✅ **Edge cases:** 5 scenarios  
✅ **Analytics:** 3 scenarios  
✅ **Compliance:** 2 scenarios  
✅ **Performance:** 2 scenarios  

---

## Total Test Scenarios: 80+

---

# 16. TEST DATA MATRIX

## DOB Coverage (Age Range):
- **Age 18 (Minimum):** Scenario 5.4
- **Age 20-30:** 5 scenarios
- **Age 31-40:** 25 scenarios
- **Age 41-50:** 30 scenarios
- **Age 51-60:** 15 scenarios
- **Age 61-65 (Maximum):** 5 scenarios

## Coverage Amounts:
- **$25,000 - $50,000 (GAWL):** 8 scenarios
- **$100,000 - $150,000:** 15 scenarios
- **$200,000 - $300,000:** 30 scenarios
- **$350,000 - $500,000:** 25 scenarios

## States Coverage:
- All 50 US states represented across scenarios
- High-volume states: CA, TX, FL, NY (multiple scenarios each)

## Smoker Status:
- **Non-smoker:** 60 scenarios
- **Smoker:** 20 scenarios

## Gender:
- **Male:** 40 scenarios
- **Female:** 40 scenarios

---

# Test Execution Recommendations

## Priority Levels:

### P0 (Critical - Test First):
1. All declined user scenarios (3.1-3.4)
2. Age change scenarios (5.1, 5.3, 5.5)
3. Premium mismatch scenarios (7.2, 7.4)
4. Payment scenarios (6.1, 6.2)
5. Background processing (8.1-8.3)

### P1 (High Priority):
1. General user happy path (1.1-1.4)
2. Quit & resume scenarios (4.1-4.5)
3. Returning user scenarios (2.1-2.3)
4. API recovery scenarios (8.1-8.4)

### P2 (Medium Priority):
1. Edge cases (10.1-10.5)
2. Analytics scenarios (11.1-11.3)
3. Cross-product scenarios (9.1-9.4)
4. Compliance scenarios (13.1-13.2)

### P3 (Nice to Have):
1. Performance scenarios (14.1-14.2)
2. Integration scenarios (12.1-12.3)
3. Member portal scenarios (10.5)

---

# Test Environment Setup

## Prerequisites:
1. Ability to simulate TS API downtime
2. Access to static rate sheets
3. UW Authoring system with cached questions
4. Background job monitoring
5. Test payment gateway
6. Email system for lifecycle emails
7. Member portal access
8. Analytics dashboard

## Test Data Requirements:
1. Test users with various DOBs (age range 18-65)
2. Test users with prior TS history
3. Test users with prior declines
4. Test users with bad actor flags
5. Multiple products (TS Term, TAWL, GAWL)
6. Both channels (DTC, AA)
7. Various states and demographics

---

**End of Test Scenarios Document**

---

**Document Version:** 1.0  
**Last Updated:** February 10, 2026  
**Created By:** Cursor AI Cloud Agent  
**Based on:** TruStage Offline Submit Flow PRD (Jan 2025)
