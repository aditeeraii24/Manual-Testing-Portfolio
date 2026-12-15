|**Daraz Nepal – Login Module: Manual Test Cases**||
| - | :- |
|*Functional / UI / validation testing of the Login pop-up on the Daraz Nepal website*||
|||
|**Project**||
|**Module under test**||
|**Application URL**||
|**Objective**||
|**In scope**||
|**Out of scope**||
|**Tester**||
|**Test type**||
|**Environment**||
|**Test data policy**||
|**Status values**||
|**Severity**||
|**Priority**||
|**Sheets**||
|**Evidence**||
|**Version**||



||
| - |
||
||
|Manual testing practice project – Daraz Nepal|
|Login (pop-up on the homepage)|
|https://www.daraz.com.np/|
|Verify that the Login module opens correctly, validates user input, masks passwords and routes users to related flows (Forgot Password, Sign Up, social login).|
|Login pop-up UI and navigation; empty / partial / invalid input validation; invalid-credential handling; password masking and show/hide; Password and Phone Number tabs; Forgot Password, Sign Up and Google/Facebook entry points; keyboard accessibility.|
|Successful authentication with real accounts, OTP delivery, completing password reset or registration, third-party (Google/Facebook) authentication, performance, security penetration testing, mobile app.|
|Aditee Rai|
|Manual – functional, negative, UI/UX, basic security|
|Desktop web browser (dark theme)|
|Dummy, non-personal values only (e.g. qa.invalid.email, Test@1234). No real credentials are used or stored. Max. one attempt for invalid-credential tests – no brute-force or bypass attempts.|
|PASS – actual matches expected | FAIL – actual differs from expected | BLOCKED – could not be completed | NOT RUN – not executed yet | N/A – not applicable|
|Critical – blocks core function or security risk | Major – major function broken, workaround exists | Moderate – function works but behaves incorrectly | Minor – cosmetic / low-impact | Trivial – negligible|
|P1 Urgent | P2 High | P3 Medium | P4 Low – how soon the defect should be fixed|
|Test Scenarios → Test Cases → Bug Log → Summary (live counts from Test Cases)|
|Screenshots are stored in the evidence/ folder and linked where available.|
|v1.1 – 14 Dec 2026 (executed)|


|**Test Scenarios**|||
| - | :- | :- |
|*High-level conditions to verify. Detailed steps and expected results are in the Test Cases sheet.*|||
||||
|**Scenario ID**|**Test Scenario**||
|TS\_LOGIN\_001|Verify that the Login pop-up opens from the homepage.||
|TS\_LOGIN\_002|Verify validation when both login fields are left empty.||
|TS\_LOGIN\_003|Verify validation for an incorrectly formatted email address.||
|TS\_LOGIN\_004|Verify that password characters are masked and the show/hide control works.||
|TS\_LOGIN\_005|Verify that the Forgot Password link opens the recovery flow.||
|TS\_LOGIN\_006|Verify validation when only one of the two fields is filled.||
|TS\_LOGIN\_007|Verify the system rejects well-formed credentials that do not belong to any account.||
|TS\_LOGIN\_008|Verify switching between the Password and Phone Number login tabs.||
|TS\_LOGIN\_009|Verify the Login pop-up can be closed without side effects.||
|TS\_LOGIN\_010|Verify the Sign up link opens the registration flow.||
|TS\_LOGIN\_011|Verify the Google and Facebook login options start the provider flow.||
|TS\_LOGIN\_012|Verify keyboard navigation and form submission with the Enter key.||



|||||
| - | :- | :- | :- |
|||||
|||||
|**Test Type**|**Priority**|**Test Case ID(s)**||
|Navigation / Functional|High|TC\_LOGIN\_001||
|Negative / Validation|High|TC\_LOGIN\_002||
|Negative / Validation|Medium|TC\_LOGIN\_003||
|UI / Security (basic)|Medium|TC\_LOGIN\_004||
|Navigation / Functional|Medium|TC\_LOGIN\_005||
|Negative / Validation|High|TC\_LOGIN\_006, TC\_LOGIN\_007||
|Negative / Functional|High|TC\_LOGIN\_008||
|Functional / UI|Medium|TC\_LOGIN\_009||
|Navigation / UI|Low|TC\_LOGIN\_010||
|Navigation / Functional|Medium|TC\_LOGIN\_011||
|Navigation / Integration|Medium|TC\_LOGIN\_012||
|Usability / Accessibility|Low|TC\_LOGIN\_013||



||
| - |
||
||
|**Notes / Preconditions**|
|Daraz homepage is accessible.|
|No credentials are submitted.|
|Use a clearly invalid, non-personal value.|
|Dummy value only.|
|Do not complete a reset.|
|Dummy values only.|
|Single attempt only; non-existent dummy account.|
|Login pop-up is open.|
|Login pop-up is open.|
|Do not complete registration.|
|Stop at the provider sign-in screen; no third-party credentials.|
|Keyboard only.|


|**Test Cases**|||||
| - | :- | :- | :- | :- |
|*Detailed, executable test cases for the Login module. Status is selected from a drop-down; the Summary sheet updates automatically.*|||||
||||||
|**Test Case ID**|**Scenario ID**|**Test Case Title**|**Priority**||
|TC\_LOGIN\_001|TS\_LOGIN\_001|Verify Login pop-up opens from homepage|High||
|TC\_LOGIN\_002|TS\_LOGIN\_002|Verify validation for empty fields|High||
|TC\_LOGIN\_003|TS\_LOGIN\_003|Verify invalid email format is handled|Medium||
|TC\_LOGIN\_004|TS\_LOGIN\_004|Verify password is masked and show/hide works|Medium||
|TC\_LOGIN\_005|TS\_LOGIN\_005|Verify Forgot Password navigation|Medium||
|TC\_LOGIN\_006|TS\_LOGIN\_006|Verify validation when password is empty|High||
|TC\_LOGIN\_007|TS\_LOGIN\_006|Verify validation when Phone/Email is empty|High||
|TC\_LOGIN\_008|TS\_LOGIN\_007|Verify login with unregistered credentials is rejected|High||
|TC\_LOGIN\_009|TS\_LOGIN\_008|Verify Password / Phone Number tab switching|Medium||
|TC\_LOGIN\_010|TS\_LOGIN\_009|Verify Login pop-up closes with the X icon|Low||
|TC\_LOGIN\_011|TS\_LOGIN\_010|Verify Sign up link navigation|Medium||



|TC\_LOGIN\_012|TS\_LOGIN\_011|Verify Google and Facebook login options open provider flow|Medium|
| - | - | - | :-: |
|TC\_LOGIN\_013|TS\_LOGIN\_012|Verify keyboard navigation and Enter-key submit|Low|



||||
| - | :- | :- |
||||
||||
|**Preconditions**|**Test Data**||
|Daraz Nepal homepage is loaded.|None||
|Login pop-up is open on the Password tab.|<p>Phone/Email: blank</p><p>Password: blank</p>||
|Login pop-up is open on the Password tab.|<p>Phone/Email: qa.invalid.email</p><p>Password: Test@1234 (dummy)</p>||
|Login pop-up is open on the Password tab.|Password: Test@1234 (dummy)||
|Login pop-up is open; Forgot password link is visible.|None||
|Login pop-up is open on the Password tab.|<p>Phone/Email: qa.tester@example.com (dummy)</p><p>Password: blank</p>||
|Login pop-up is open on the Password tab.|<p>Phone/Email: blank</p><p>Password: Test@1234 (dummy)</p>||
|Login pop-up is open on the Password tab.|<p>Phone/Email: qa.unregistered.user@example.com</p><p>Password: Test@1234 (dummy)</p>||
|Login pop-up is open on the Password tab.|None||
|Login pop-up is open.|None||
|Login pop-up is open.|None||



|Login pop-up is open.|None|
| - | - |
|Login pop-up is open; use keyboard only.|<p>Phone/Email: blank</p><p>Password: blank</p>|



|||
| - | :- |
|||
|||
|**Steps to Execute**||
|<p>1\. Open https://www.daraz.com.np/.</p><p>2\. Click Login in the page header.</p><p>3\. Observe the interface displayed.</p>||
|<p>1\. Leave both fields empty.</p><p>2\. Click LOGIN once.</p><p>3\. Observe any validation message or field highlight.</p>||
|<p>1\. Enter qa.invalid.email in the Phone/Email field.</p><p>2\. Enter the dummy password.</p><p>3\. Click LOGIN once.</p><p>4\. Record the response.</p>||
|<p>1\. Click the Password field and type the dummy value.</p><p>2\. Observe how characters are displayed.</p><p>3\. Click the eye icon and observe.</p><p>4\. Click the eye icon again.</p>||
|<p>1\. Click the Forgot password? link.</p><p>2\. Observe the destination.</p><p>3\. Stop before submitting any phone/email.</p>||
|<p>1\. Enter the dummy email.</p><p>2\. Leave Password empty.</p><p>3\. Click LOGIN once.</p><p>4\. Observe the response.</p>||
|<p>1\. Leave Phone/Email empty.</p><p>2\. Enter the dummy password.</p><p>3\. Click LOGIN once.</p><p>4\. Observe the response.</p>||
|<p>1\. Enter the dummy email and password.</p><p>2\. Click LOGIN once (single attempt).</p><p>3\. Record the message shown.</p>||
|<p>1\. Click the Phone Number tab and observe the form.</p><p>2\. Click the Password tab again.</p><p>3\. Observe the form.</p>||
|<p>1\. Click the X icon at the top-right of the pop-up.</p><p>2\. Observe the page.</p>||
|<p>1\. Click the Sign up link.</p><p>2\. Observe the destination.</p><p>3\. Stop before submitting any information.</p>||



|<p>1\. Click Google and observe the result.</p><p>2\. Return to Daraz and re-open Login.</p><p>3\. Click Facebook and observe the result.</p><p>4\. Close any provider window without signing in.</p>|
| - |
|<p>1\. Press Tab repeatedly and note the focus order and focus indicator.</p><p>2\. With both fields empty, press Enter.</p><p>3\. Observe the response.</p>|



|||
| - | :- |
|||
|||
|**Expected Result**||
|A Login pop-up opens over the homepage showing: Password and Phone Number tabs, Phone/Email field, Password field with show/hide icon, Forgot password link, LOGIN button, Sign up link, Google and Facebook options and a close (X) icon.||
|The form is not submitted and the user sees clear validation feedback (message or highlighted fields) indicating the required fields.||
|The input is rejected with an understandable message (invalid format or incorrect credentials). The user is not logged in and the header still shows Login.||
|Characters are masked (dots/asterisks) by default. The eye icon reveals the text on first click and masks it again on second click.||
|The password-recovery page/flow opens and clearly tells the user what to enter next (e.g. phone or email). No reset is triggered by merely opening it.||
|Submission is blocked with feedback that the password is required. The user is not logged in.||
|Submission is blocked with feedback that the Phone/Email is required. The user is not logged in.||
|Login fails with a clear, generic error (e.g. incorrect account or password) that does not reveal whether the account exists. The user stays logged out and the pop-up remains usable.||
|The active tab is visibly highlighted and the form changes to match it. The pop-up stays open, and returning to Password shows the original Phone/Email and Password fields.||
|The pop-up closes, the homepage is fully visible and interactive, and the user remains logged out. Re-opening Login shows a clean form.||
|The registration form/page opens with fields for creating a new account.||



|Each option opens the matching provider sign-in (pop-up window or redirect). Daraz remains unchanged and the user is not logged in until the provider flow is completed.|
| - |
|Focus moves in a logical order (Phone/Email → Password → show/hide → Forgot password → LOGIN) with a visible focus indicator. Enter triggers the same behaviour as clicking LOGIN.|



||||||
| - | :- | :- | :- | :- |
||||||
||||||
|**Actual Result**|**Status**|**Executed By**|**Execution Date**||
|Login pop-up opened successfully. All expected elements were visible and the interface was usable.|**PASS**|Aditee Rai|14-Dec-2026||
|Clicked LOGIN with both fields empty. No validation message, error prompt or field highlight appeared; the pop-up stayed unchanged.|**FAIL**|Aditee Rai|14-Dec-2026||
|Entered qa.invalid.email with the dummy password. An "Invalid number" message was displayed and login was not successful.|**PASS**|Aditee Rai|14-Dec-2026||
|Password was masked by default. The eye icon showed and hid the password correctly.|**PASS**|Aditee Rai|14-Dec-2026||
|Forgot password opened the password reset page, which prompted the user to enter a phone number for account recovery. No reset was submitted.|**PASS**|Aditee Rai|14-Dec-2026||
|Login was blocked and a message prompted the user to enter a password.|**PASS**|Aditee Rai|14-Dec-2026||
|Login was blocked, but no validation message or field highlight appeared for the empty Phone/Email field.|**FAIL**|Aditee Rai|14-Dec-2026||
|Login failed with the message "Invalid account/password". An additional "You can't leave this empty field" message was also displayed.|**PASS**|Aditee Rai|14-Dec-2026||
|The Password and Phone Number tabs switched successfully and each displayed its own login form.|**PASS**|Aditee Rai|14-Dec-2026||
|The login pop-up closed after clicking the X icon.|**PASS**|Aditee Rai|14-Dec-2026||
|The Sign up link opened the registration page, displaying the account creation form.|**PASS**|Aditee Rai|14-Dec-2026||



|The Google option opened the Google sign-in flow; the user could proceed after accepting the Terms and Conditions.|**PASS**|Aditee Rai|14-Dec-2026|
| - | :-: | - | :-: |
|No visible focus movement or focus indicator appeared when pressing the Tab key.|**FAIL**|Aditee Rai|14-Dec-2026|



|||
| - | :- |
|||
|||
|**Evidence**|**Remarks**|
|evidence/TC\_LOGIN\_001\_login\_modal.png|Opens as a modal over the homepage, not as a separate page.|
|evidence/TC\_LOGIN\_002\_empty\_submit\_no\_validation.png|Defect logged as BUG\_LOGIN\_001.|
||Message refers to a "number" although the field accepts phone or email, so it is not specific for an email-style input (minor wording observation).|
|||
|||
||Password field shows feedback, but the empty Phone/Email field does not (see TC\_LOGIN\_007).|
||Defect logged as BUG\_LOGIN\_002.|
||Generic error does not reveal whether the account exists. The extra "empty field" message is unexpected when both fields are filled – recheck.|
|||
|||
|||


||Facebook option was not verified in this run.|
| - | - |
||Enter-key step was not recorded in this run. Defect logged as BUG\_LOGIN\_003.|


|**Bug / Defect Log**||||
| - | :- | :- | :- |
|*Defects found during execution. Severity = impact; Priority = urgency of the fix.*||||
|||||
|**Bug ID**|**Related Test Case**|**Summary**||
|BUG\_LOGIN\_001|TC\_LOGIN\_002|No validation feedback when Login is submitted with empty fields||
|BUG\_LOGIN\_002|TC\_LOGIN\_007|No validation feedback when Phone/Email is empty and a password is entered||
|BUG\_LOGIN\_003|TC\_LOGIN\_013|No visible keyboard focus indicator in the Login pop-up||



||||
| - | :- | :- |
||||
||||
|**Environment**|**Preconditions**||
|Desktop web browser (dark theme), https://www.daraz.com.np/|Login pop-up is open on the Password tab; both fields are empty.||
|Desktop web browser (dark theme), https://www.daraz.com.np/|Login pop-up is open on the Password tab.||
|Desktop web browser (dark theme), https://www.daraz.com.np/|Login pop-up is open; keyboard only.||



||||
| - | :- | :- |
||||
||||
|**Steps to Reproduce**|**Expected Result**||
|<p>1\. Open https://www.daraz.com.np/.</p><p>2\. Click Login in the header.</p><p>3\. Leave Phone/Email and Password empty.</p><p>4\. Click LOGIN.</p>|A validation message or field highlight tells the user which required fields are missing.||
|<p>1\. Open https://www.daraz.com.np/ and click Login.</p><p>2\. Leave Phone/Email empty.</p><p>3\. Enter a dummy password (Test@1234).</p><p>4\. Click LOGIN.</p>|A validation message or highlight tells the user that Phone/Email is required.||
|<p>1\. Open https://www.daraz.com.np/ and click Login.</p><p>2\. Press the Tab key repeatedly.</p><p>3\. Observe the focus.</p>|Focus moves through the fields and links in a logical order with a clearly visible focus indicator.||



|||||
| - | :- | :- | :- |
|||||
|||||
|**Actual Result**|**Severity**|**Priority**||
|Nothing happens: no error message, prompt or field highlight is shown, so the user gets no indication why login did not proceed.|Minor|P3 – Medium||
|Login is blocked but no message or highlight is shown for the empty Phone/Email field.|Minor|P3 – Medium||
|No visible focus movement or focus indicator appears when pressing Tab.|Moderate|P3 – Medium||



|||||
| - | :- | :- | :- |
|||||
|||||
|**Evidence**|**Status**|**Reported Date**||
|evidence/TC\_LOGIN\_002\_empty\_submit\_no\_validation.png|New|14-Dec-2026||
||New|14-Dec-2026||
||New|14-Dec-2026||



||
| - |
||
||
|**Notes**|
|Reproduced on 14-Dec-2026. Low security impact; affects usability and form guidance.|
|Inconsistent with TC\_LOGIN\_006, where an empty password does show a message. Related to BUG\_LOGIN\_001.|
|Accessibility issue for keyboard-only users (WCAG 2.4.7 Focus Visible).|


|**Test Execution Summary**|||||
| - | - | - | :- | :- |
|*Counts are calculated live from the Test Cases and Bug Log sheets.*|||||
||||||
|**Metric**|**Value**||||
|Total test cases|13||||
|PASS|10||||
|FAIL|3||||
|BLOCKED|0||||
|NOT RUN|0||||
|N/A|0||||
|Executed (PASS + FAIL)|13||||
|Execution progress|100%||||
|Pass rate (of executed)|77%||||
|Defects logged|3||||
|Open defects|3||||
||||||
|**Status by priority**|||||
|**Priority**|**Total**|**PASS**|**FAIL**|**NOT RUN**|
|High|5|3|2|0|
|Medium|6|6|0|0|
|Low|2|1|1|0|

