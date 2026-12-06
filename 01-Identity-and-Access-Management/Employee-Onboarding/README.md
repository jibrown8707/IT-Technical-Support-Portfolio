# Employee Onboarding

## Service Request Overview

A request was submitted to create a new employee account for a Sales department employee. The objective was to provision the account, verify its configuration, and ensure the appropriate account security settings were in place.

## Step 1: Review the Service Request

Reviewed the employee onboarding request to identify the employee's information, department, job title, and account provisioning requirements.

Employee information:

- Name: Taylor Nguyen
- Job title: Account Executive
- Department: Sales

Reviewing the service request before creating an account helps ensure that the account is provisioned for the correct employee and placed within the appropriate organizational structure.

![Employee Onboarding Service Request](01-service-request.png)

## Step 2: Provision the User Account

Created a new user account in Active Directory within the Sales organizational unit (OU).

Organizational unit location:

`northline.corp/Corp/Employees/Sales`

An organizational unit is a container within Active Directory used to organize users, computers, and other directory objects.

Placing the account within the appropriate organizational unit supports centralized administration, organizational structure, and the application of relevant Group Policies.

![User Account Provisioning](02-account-provisioning.png)

## Step 3: Verify the User Account

Reviewed the newly created account to verify that the employee's information and account configuration were correct.

Verified account identifiers:

- User principal name (UPN): tnguyen@northline.corp
- Pre-Windows 2000 logon name: tnguyen
- Organizational unit: Sales

The user principal name identifies the user's account in an email-style format, while the Pre-Windows 2000 logon name supports compatibility with traditional Windows authentication environments.

Verifying account information after provisioning helps prevent configuration errors that could interfere with authentication and account administration.

![User Account Verification](03-account-verification.png)

## Step 4: Verify Account Security Settings

Reviewed the account's security configuration and verified the following settings:

- Account enabled
- User must change password at next logon
- Account not locked out

Requiring a password change at the next logon allows the employee to replace the initial password with a password of their own.

Verifying that the account is enabled and not locked out helps identify account-level restrictions that could prevent authentication.

![Account Security Verification](04-account-security-verification.png)

## Step 5: Document the Service Request Resolution

Documented the account provisioning process and verification results in the service request.

Resolution documentation provides a record of the administrative actions performed and the account settings verified during the onboarding process.

This information supports accountability, service desk continuity, and future troubleshooting.

![Service Request Resolution](05-ticket-resolution.png)

## Outcome

Successfully provisioned a new employee account within the appropriate Active Directory organizational unit and verified its account identifiers, status, and password security settings.

Verification focused on the directory account configuration rather than an actual employee workstation sign-in.

## Technical Skills Demonstrated

- Active Directory user administration
- Employee account provisioning
- Organizational unit management
- User account verification
- User principal name configuration
- Account security verification
- Password management
- Identity and access management
- Service request documentation

## Tools and Environment

- Simulated enterprise support environment
- Active Directory
- Service desk ticketing system
