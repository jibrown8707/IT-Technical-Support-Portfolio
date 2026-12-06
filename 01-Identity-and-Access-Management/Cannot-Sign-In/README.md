# User Sign-In Troubleshooting

## Incident Overview

A user reported being unable to sign in to their assigned workstation. The objective was to investigate the authentication failure, identify the cause, perform the appropriate corrective action, and verify the account status.

## Step 1: Review the Sign-In Failure

Reviewed the reported authentication issue and examined the error displayed during the user's sign-in attempt.

The error indicated that the user's account was locked out.

Reviewing the error message before making administrative changes helps narrow down the potential cause of an authentication failure and prevents unnecessary troubleshooting.

![Sign-In Failure](./01-sign-in-failure.png)

## Step 2: Investigate the User Account

Accessed Active Directory and reviewed the affected user's account status.

The investigation identified an account lockout.

Distinguishing between a locked account and a disabled account is important because each condition requires a different administrative action.

An account lockout is a security mechanism that restricts authentication when conditions defined by an organization's account lockout policy are met, such as exceeding the permitted number of unsuccessful sign-in attempts.

A disabled account, in comparison, is administratively prevented from authenticating until it is enabled.

![Account Diagnosis](./02-account-diagnosis.png)

## Step 3: Perform Account Recovery

Performed the account unlock action to remove the authentication restriction.

Unlocking the account was the appropriate corrective action because the investigation identified an account lockout.

This approach addressed the identified issue without requiring unnecessary changes to the user's password, account permissions, or security group memberships.

![Account Resolution](./03-account-resolution.png)

## Step 4: Verify Account Status

Reviewed the account status after performing the unlock action and confirmed that the account was no longer locked.

Verification is an essential part of the troubleshooting process because performing a corrective action alone does not establish that the intended change was successful.

![Account Unlocked](./04-account-unlocked.png)

## Root Cause

The immediate cause of the authentication failure was a locked user account.

The underlying event that triggered the account lockout was not established during this investigation.

Potential causes of account lockouts include:

- Repeated unsuccessful sign-in attempts
- Outdated saved credentials
- Applications attempting to authenticate using an old password
- Unauthorized authentication attempts

Recurring account lockouts may require further investigation to identify the underlying cause.

## Resolution

Identified the locked user account through Active Directory, performed the account unlock action, and verified that the account was no longer locked.

The account lockout was successfully removed. A subsequent successful user sign-in would provide final confirmation that workstation access had been restored.

## Security Considerations

- Verify the user's identity before performing account recovery.
- Distinguish account lockouts from disabled accounts.
- Avoid unnecessary password resets or permission changes.
- Follow organizational account recovery procedures.
- Investigate recurring or suspicious account lockouts.
- Document administrative actions and verification results.

## Technical Skills Demonstrated

- Active Directory user account administration
- Authentication troubleshooting
- Account status investigation
- Account lockout resolution
- Root cause analysis
- Corrective action verification
- Identity and access management
- Technical incident documentation

## Tools and Technologies

- Active Directory
- Windows authentication interface
- Simulated enterprise support environment
