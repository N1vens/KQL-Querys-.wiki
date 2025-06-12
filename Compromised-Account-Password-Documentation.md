This query is to be used when an account has unfamiliar login attempts without granted access. This query tells the analyst the actor has the accounts username/password but is denied access due to MFA requirements. Indication the password is compromised and must be changed. 

Error Codes Explained:

50076 (MFA required due to policy, but not completed)- The user entered the correct password, but MFA was required and not completed. Often triggered by Conditional Access.

500121 (MFA challenge failed)- The user passed the password step but failed the MFA challenge (e.g., denied, timeout, or no response).

50079 (MFA required and enforced, but not completed)- Similar to 50076, but often used when MFA is enforced by policy and the user didn’t complete it.

53003 (Blocked by Conditional Access)- The user passed primary auth, but Conditional Access blocked the sign-in (e.g., due to location, device, or risk).

50158 (Session expired or invalid)- Often occurs after successful primary auth when the session token is invalid or expired.

53004 (AcceptCompliantDevice not configured)- User passed password auth, but Conditional Access required a compliant device and the org hasn’t configured the setting (common with guest users).

50074 (User needs to perform multi-factor authentication (MFA))- The user entered the correct password, but failed or skipped MFA. Indicates the actor likely has the password.