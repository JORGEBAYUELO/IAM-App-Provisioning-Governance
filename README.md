# Application Provisioning and Access Governance with Microsoft Entra ID and AWS

This lab integrates Microsoft Entra ID with AWS IAM Identity Center to manage application access through SAML single sign-on, SCIM provisioning, and a group access review. Two test users initially receive AWS access through one Entra security group. A reviewer approves Maya Patel and denies Liam Carter. After the review results apply, Entra removes Liam from the group, the provisioning service updates AWS and disables his AWS identity, and a fresh sign-in attempt is blocked. Maya retains access.

**Status:** Implementation and core validation completed on November 29, 2026.

Part of my [IAM Portfolio](https://github.com/JORGEBAYUELO/IAM-Portfolio).

## Verified outcomes

| Validation | Observed result |
| --- | --- |
| Initial provisioning | Two users and one group provisioned to AWS |
| Initial SSO | Both Maya and Liam reached the AWS console |
| Review decisions | Maya approved; Liam denied |
| Result application | Review status changed to `Result applied` |
| Entra membership | Only Maya remained in the assigned group |
| AWS membership | Only Maya remained in the corresponding SCIM group |
| AWS user lifecycle | Maya remained enabled; Liam became disabled |
| Liam after review | AWS app disappeared from My Apps; direct portal sign-in returned `AADSTS50105` |
| Maya after review | Fresh sign-in still reached the AWS console |
| Provisioning evidence | Successful group updates and a successful `Disable` operation for Liam |

## Scenario and scope

Maya and Liam are Finance test users. Their initial duties require access to the same limited AWS role. The review models a change in duties: Maya continues to require access, while Liam no longer needs it.

The lab uses cloud users and a cloud security group. It demonstrates removal of application access without deleting Liam's Entra account. The final AWS user record remains present but disabled.

### Architecture

```mermaid
flowchart TD
    R["Reviewer in Entra My Access"] -->|Approve or deny| G["Entra security group"]
    G -->|Assignment scopes synchronization| P["Entra SCIM provisioning"]
    P -->|Users and group membership| W["AWS IAM Identity Center"]
    E["Microsoft Entra ID"] -->|SAML authentication| W
    W -->|Assigned permission set| C["AWS account console"]
```

SAML establishes the user's identity during sign-in. SCIM manages the target identities and group membership. The access review changes the Entra group that controls both application assignment and provisioning scope. The AWS permission set determines what an authorized user can do after reaching the AWS account.

## Environment and prerequisites

| Component | Lab configuration |
| --- | --- |
| Identity provider | Microsoft Entra ID |
| Service provider | AWS IAM Identity Center |
| Enterprise application | `IAM AWS Access Portal`, using the AWS IAM Identity Center gallery integration |
| Membership group | `SG-App-Provisioning-Users` |
| Test identities | Maya Patel and Liam Carter, cloud member users |
| Licensing used | Microsoft Entra ID P2 trial licenses assigned to both test users |
| AWS deployment | Organization instance, Single-Region, `us-east-1`, AWS owned encryption key |
| Provisioning | SCIM, scoped to assigned users and groups |
| Permission set | `IAMLabRegionReader`, one hour session duration |
| Reviewer | `IAM Lab Administrator` |
| Review | `AWS Lab Group Access Review`, one time, all members of the selected group |

Administrative access was required in both platforms. Application configuration used the tenant's Global Administrator account; the review decisions were submitted separately as IAM Lab Administrator. This records the lab's implementation, rather than prescribing Global Administrator for routine operations.

An AWS Organizations management account was used for this personal lab. A separate member account is a better target for a larger sandbox environment. No application workloads were deployed.

Tenant domains, account identifiers, and endpoint values are environment specific. Use your own values when reproducing the configuration. SCIM bearer tokens and passwords must remain outside the repository.

## 1. Create the application access group

In Entra ID, create a security group named `SG-App-Provisioning-Users` with **Assigned** membership. Keep role assignment disabled for this group. Assign the lab administrator as an owner.

This group becomes the single membership control for this lab's AWS application assignment.

![Entra application provisioning group](Images/01-App-Provisioning-Group.png)

## 2. Enable AWS IAM Identity Center

Enable an organization instance in `us-east-1`. Select **Single-Region** deployment and an **AWS owned key** for this lab. Confirm IAM Identity Center is enabled before configuring the external identity provider.

![Single-Region Identity Center setup](Images/02-AWS-Identity-Center-Single-Region-Setup.png)

![Identity Center enabled](Images/03-AWS-Identity-Center-Enabled.png)

## 3. Establish SAML federation

Add the **AWS IAM Identity Center** application from the Entra gallery and rename it `IAM AWS Access Portal`.

![Enterprise application](Images/04-Entra-AWS-Enterprise-Application.png)

Configure SAML using the AWS service provider metadata:

1. In AWS IAM Identity Center, begin changing the identity source to an external identity provider and obtain the AWS service provider metadata.
2. Import that metadata into the Entra application's SAML configuration.
3. Confirm the identifier and reply URL match the AWS metadata. Configure the AWS access portal sign-in URL for the instance.
4. Set the unique user identifier, or NameID, to `user.userprincipalname` with the **Email address** format.
5. Download the Entra federation metadata XML and import it into AWS.
6. Complete the identity source change and verify the external identity provider configuration.

The SAML identifier must align with the username provisioned into AWS. This lab uses the Entra UPN for both.

![Entra SAML configuration](Images/05-Entra-AWS-SAML-Configuration.png)

![AWS external identity provider configured](Images/06-AWS-External-Identity-Provider.png)

## 4. Connect SCIM provisioning

In AWS IAM Identity Center, enable automatic provisioning. Copy the SCIM endpoint and access token securely. The token is a credential; do not commit it or reveal it in screenshots.

![AWS automatic provisioning enabled with token hidden](Images/07-AWS-SCIM-Provisioning-Enabled.png)

In the Entra application's provisioning configuration, open **Connectivity**. Enter the AWS IPv4 SCIM endpoint as the **Tenant URL** and the access token as the **Secret token**. Run **Test connection**, confirm success, and save the connection.

The Tenant URL here is the AWS SCIM service endpoint, not the Entra tenant's `onmicrosoft.com` domain.

![Successful SCIM connection with credentials hidden](Images/08-Entra-AWS-SCIM-Connection.png)

Set the provisioning scope to **Sync only assigned users and groups**. The configuration also retained accidental deletion protection with a threshold of 500, and **Skip out of scope deletions** was disabled.

![Provisioning scope](Images/09-Entra-Provisioning-Scope.png)

Assign `SG-App-Provisioning-Users` to the enterprise application using its **User** role. Neither test user was separately assigned directly to the app.

![Group assigned to the enterprise application](Images/10-Entra-AWS-Group-Assignment.png)

## 5. Verify attribute mappings

The new provisioning interface exposes **Users** and **Groups** tabs under **Attribute mapping**. The gallery mappings were retained. The following are the key user mappings checked in this lab:

| Entra source | AWS SCIM target | Purpose |
| --- | --- | --- |
| `userPrincipalName` | `userName` | Username; matching precedence 1 |
| `displayName` | `displayName` | Display name |
| `givenName` | `name.givenName` | First name |
| `surname` | `name.familyName` | Last name |
| `mail` | `emails[type eq "work"].value` | Work email |
| `objectId` | `externalId` | Source object identifier |
| `Not([IsSoftDeleted])` | `active` | Lifecycle state mapping |

The `active` mapping is one part of the gallery configuration. The observed disable operation after assignment removal is documented in the final provisioning logs.

![User attribute mappings](Images/11-Entra-AWS-User-Mappings.png)

| Entra group source | AWS SCIM target |
| --- | --- |
| `displayName` | `displayName`, matching precedence 1 |
| `members` | `members` |
| `objectId` | `externalId` |

![Group attribute mappings](Images/12-Entra-AWS-Group-Mappings.png)

## 6. Provision the test users and group

Create Maya Patel and Liam Carter as enabled cloud member users. Populate first name, last name, display name, UPN, work email, and the Finance department. The work email matches the UPN in this lab. Assign the P2 licenses and add both users as **direct members** of `SG-App-Provisioning-Users`.

![Both test users in the Entra group](Images/13-Entra-Provisioning-Test-Users.png)

Start provisioning and inspect the initial cycle. Confirm successful user creation and group operations in the provisioning logs.

![Initial provisioning operations](Images/14-Entra-AWS-Initial-Provisioning.png)

In AWS, verify that both users are enabled and were created by SCIM. Open the synchronized group and confirm both members are present.

![SCIM provisioned AWS users](Images/15-AWS-Provisioned-Users.png)

![Initial AWS group membership](Images/16-AWS-Provisioned-Group-Members.png)

## 7. Assign limited AWS account permissions

Create a custom permission set named `IAMLabRegionReader` with a one hour session duration. Use this inline policy without attaching additional managed policies:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ViewRegionStatus",
      "Effect": "Allow",
      "Action": [
        "account:ListRegions",
        "account:GetRegionOptStatus"
      ],
      "Resource": "*"
    }
  ]
}
```

Assign the synchronized group to the AWS account using this permission set. The screenshot records the successful group assignment.

![AWS account group and permission set assignment](Images/17-AWS-Group-Permission-Assignment.png)

The policy intentionally grants a narrow set of Region status actions. The console sign-in tests below establish access to the assigned role. They do not independently verify successful execution of those two API actions.

## 8. Establish the initial SSO baseline

Use separate fresh browser sessions for each user. Sign in to Microsoft My Apps, launch `IAM AWS Access Portal`, select the AWS account and `IAMLabRegionReader`, and confirm the AWS console opens under the correct user identity.

Both users successfully reached the console before the access review.

![Maya initial AWS SSO](Images/18-Maya-AWS-SSO.png)

![Liam initial AWS SSO](Images/19-Liam-AWS-SSO.png)

Console Home widgets displayed access denied messages for services outside the narrow permission set. Those widget errors did not prevent successful SSO and role access.

## 9. Create and perform the group access review

Create `AWS Lab Group Access Review` under **ID Governance → Access reviews**, targeting `SG-App-Provisioning-Users`.

| Setting | Lab value |
| --- | --- |
| Resource | Selected group: `SG-App-Provisioning-Users` |
| Scope | All users, displayed as Everyone in the review overview |
| Stages | Single stage |
| Reviewers | Selected user: IAM Lab Administrator |
| Recurrence | One time |
| Scheduled period | November 29–30, 2026 |
| Auto apply results to resource | Enabled |
| If reviewers do not respond | No change |
| Justification required | Enabled |

The review initially showed `Not started` and zero users. Once active, it displayed both group members. The zero count during initialization was not treated as proof of an empty review scope.

![Active review with two users](Images/20-Entra-Access-Review-Created.png)

Sign in to Microsoft My Access as the selected reviewer and record these decisions:

| User | Decision | Business rationale |
| --- | --- | --- |
| Maya Patel | Approve | Continues to require the lab's AWS access |
| Liam Carter | Deny | Simulated change in duties; AWS access no longer required |

![Reviewer decisions](Images/21-Entra-Access-Review-Decisions.png)

After both decisions were recorded, the administrator **stopped the review early**. Result application was automatic, with no manual group removal or manual AWS disable performed. The observed status progressed from `Complete` to `Applying` and then `Result applied`.

A completed review and an applied review are distinct states. While the review showed `Complete`, the results had not yet changed group membership. Validation continued until application and the actual membership change were confirmed.

![Review results applied](Images/22-Entra-Access-Review-Applied.png)

## 10. Verify membership changes and AWS disablement

Refresh the Entra group. Only Maya remains after the results apply.

![Entra group after the review](Images/23-Entra-Group-After-Review.png)

Refresh the corresponding AWS group. Only Maya remains there as well, and the group is managed through SCIM.

![AWS group after the review](Images/24-AWS-Group-After-Review.png)

Inspect the AWS Users list. Maya is **Enabled** and Liam is **Disabled**. Liam's record was retained; it was not deleted.

![Liam disabled in AWS while Maya remains enabled](Images/25-AWS-Liam-Disabled.png)

## 11. Test access after the review

Close all Incognito windows before starting each user's test, so the test does not reuse the other user's session.

### Liam: application assignment removed

In a fresh Liam session, the AWS application no longer appears in My Apps.

![Liam no longer sees the AWS application](Images/26-Liam-MyApps-After-Review.png)

Opening the AWS access portal directly returns **AADSTS50105**. The Entra error explicitly states that Liam is blocked because he no longer has direct or qualifying group assignment to the application.

This establishes enforcement at Entra's application assignment gate. It does not claim that this particular attempt reached AWS and was rejected by AWS's disabled-user check; AWS disablement was separately verified in its Users list.

![Liam direct sign-in blocked](Images/27-Liam-Access-Denied.png)

### Maya: approved access retained

In a separate fresh Maya session, the application remains available and launching the assigned role still reaches the AWS console.

![Maya retains AWS console access](Images/28-Maya-Access-Retained.png)

## 12. Correlate the SCIM operations

The Entra provisioning logs show successful group updates followed by a successful **Disable** operation for Liam. The recorded disable event occurred at **4:21:31 PM CST on November 29, 2026**, immediately after successful group updates.

![Successful SCIM group updates and Liam disable operation](Images/29-Entra-SCIM-Deprovisioning-Logs.png)

Together, the review state, Entra group membership, provisioning logs, AWS state, and fresh sign-in tests establish the observed governance workflow.

## Lessons learned and validation limits

- **Authentication, provisioning, and authorization serve different purposes.** SAML handles federation, SCIM handles identities and memberships, and the AWS permission set controls account permissions.
- **A group review can drive downstream application access removal.** The denied decision changed the group that governed application assignment and provisioning scope.
- **Disablement does not require deleting the identity.** Liam remained a valid Entra test user and retained a disabled AWS record after this application access removal.
- **Background processing is asynchronous.** Review initialization, result application, and downstream synchronization are separate stages. Verify states and logs instead of assuming completion from a decision alone.
- **New sign-in denial does not prove immediate termination of existing sessions.** This lab tested fresh sessions. Existing AWS IAM role sessions can persist for their configured duration; the lab's permission set used one hour. Immediate revocation of previously issued sessions was not tested.
- **Console access is not a complete permissions test.** SSO and role selection succeeded, but the two Region API actions were not independently exercised.
- **This was a one time review.** Recurring certification, unattended periodic reviews, and a production offboarding process were not tested.

## Evidence and credential handling

All 29 screenshots are referenced alongside the relevant implementation or validation step in `Images/`. Selected identifiers are masked in the evidence. Tenant domains, account IDs, and object IDs are identifiers rather than authentication secrets; SCIM tokens, passwords, and private keys must never be committed.

The repository documents a personal lab. Use environment specific metadata and appropriate administrative privileges when reproducing it.

## References

- [Microsoft: Configure automatic provisioning for AWS IAM Identity Center](https://learn.microsoft.com/en-us/entra/identity/saas-apps/aws-single-sign-on-provisioning-tutorial)
- [AWS: Connect Microsoft Entra ID to IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/idp-microsoft-entra.html)
- [Microsoft: Complete an access review of groups and applications](https://learn.microsoft.com/en-us/entra/id-governance/complete-access-review)
- [AWS: Understanding authentication sessions in IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/authconcept.html)
