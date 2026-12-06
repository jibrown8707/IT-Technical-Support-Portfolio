# Security Group Management

## Incident Overview

A user reported being unable to access a quarterly report despite having received approval. The objective was to investigate the user's existing permissions, identify the missing security group membership, and provide the authorized level of access.

## Step 1: Review the Access Request

Reviewed the reported access issue and the approved access request before making any changes in Active Directory.

Access request details:

- User: Ema Finn
- Username: efinn
- Approval reference: AR-18
- Authorized security group: Report-Readers
- Requested access: Read-only access to the quarterly report

Reviewing the approved request establishes which permissions the user is authorized to receive and prevents unauthorized access from being granted.

![Approved Access Request](01-access-request.png)

## Step 2: Investigate and Assign Security Group Membership

Reviewed the user's existing group memberships in Active Directory.

The user was a member of Domain Users but was missing the approved Report-Readers security group membership.

Added the user to the Report-Readers security group without modifying existing group memberships or assigning additional permissions.

A security group allows administrators to manage access to resources collectively rather than assigning permissions individually to each user.

The Report-Readers group was selected instead of Report-Editors because the approved request authorized read-only access, not permission to modify reports.

This follows the principle of least privilege, which limits users to the permissions necessary to perform their assigned responsibilities.

![Security Group Assignment](02-security-group-assignment.png)

## Step 3: Verify Group Membership and Permissions

Reviewed the user's group memberships after applying the change.

Verified group memberships:

- Domain Users
- Report-Readers

Confirmed that the user was not a member of Report-Editors.

Verification ensures that the intended administrative change was applied correctly without granting excessive permissions.

Group membership verification establishes that the authorized access configuration is in place. End-user confirmation is a separate verification step used to establish whether the resource can actually be accessed.

![Security Group Membership Verification](03-verified-permission.png)

## Step 4: Document the Incident Resolution

Documented the identified access issue, corrective action, and group membership verification in the incident record.

The documentation established that the user was missing the approved security group membership and that the account was updated to include Report-Readers.

Maintaining accurate resolution notes provides an administrative record of permission changes, supports accountability, and assists with future access-related troubleshooting.

![Incident Resolution Notes](04-resolution-notes.png)

## Outcome

Identified the missing security group membership and assigned the authorized Report-Readers group to the user's Active Directory account.

Verified that the approved group membership was present while preserving existing permissions and avoiding unauthorized editing privileges.

## Technical Skills Demonstrated

- Active Directory administration
- Security group management
- Access request validation
- Authorization troubleshooting
- Group membership administration
- Permission verification
- Principle of least privilege
- Access control management
- Incident resolution documentation

## Tools and Environment

- Simulated enterprise support environment
- Active Directory
- Security groups
- Service desk ticketing system
