The following reflect a glossary of common terms which are used across the IAMBing System:

### Identities
An identity is a person, organization, or service which has some sort of relationship with Binghamton University. All identities have a name (First Name / Last Name), and various other attributes and unique identifiers.  While a singular identity will likely have numerous accounts across a wide variety of systems, the same identity should never exist more than once within the IAMBing system.  

While the majority of identities will be people, in certain scenarios, an "identity" may be created to reflect a department (organization) or some alternative entity (service) which does not reflect an actual person.  Example: the "artdepartment" and "artdepartment@binghamton.edu" accounts may be tied to an "Art Department" identity, which is specifically created maintain and track those particular accounts. 

While it is possible to assign organization accounts to a "person" identity, the practice is discouraged.  This is a significant departure from the way "Secondary Accounts" were provisioned under the old Accounts Management system, and the practice will need to be changed as those accounts are migrated into the new IAM system.

### Sponsored Identities
A identity may become 'sponsored', in the event where that identity is specifically tied to some other identity for sponsorship.  For example, in the situation where there exists an 'Art Department' identity, it may be preferred that the 'Art Department' identity be sponsored by the 'Jane Doe' identity (in this case an actual person).

While an identity can only be **sponsored** by a single identity, a given identity may **sponsor** several different identity.    

### Systems
A system is an entity into which an account may be provisioned, and identity may log into.  The following are some examples of Systems:
* Active Directory
* Google Workspaces
* myBinghamton
* XTender

### Accounts
An account is a literal account as provisioned within a particular system.  Each account has an account_id which uniquely identifies itself within the target system.  (This could be a username, an email address, or even a unique identifier like a BNumber)  Identities may have zero or more accounts in any particular system as required to fulfill their entitlements.  For example, the identity "Jane Doe" might have the following accounts and account_ids within the following systems:
* BU Domain (AD) - jdoe, jdoe1
* Google Workspaces - jdoe@binghamton.edu, jdoe1@binghamton.edu
* Banner - B0012345

Notably, while a singular identity may have more than one account in any particular system, best practices suggest that this should be limited to a single account per system per identity where possible.

In addition to automatically provisioned Accounts, it is also possible (with the right permissions) to manually override an individual identity's accounts.   In these situations, an administrator may create an additional account for a particular identity, beyond those accounts which were automatically provisioned based on that identity's entitlements.  It should be noted that special care needs to be given when creating new accounts to ensure that the accounts which are created match the entitlements which have been provisioned.  For example, if a Google Workspaces account is manually provisioned for an 'applicant', that account would be automatically deleted as soon as it is created, as Applicants do not have entitlements which would allow them to have a Google Workspace account.

### Groups
A group is a collection of identities which meet a similar set of criteria.  Groups fall into the following two categories:
* Automatically Provisioned Groups - These are groups for whom the population of identities contained therein can only be programmatically modified by way of exposed APIs.  
* Manually Managed Groups - These are groups for whom the population can be manually modified.

### Entitlements
An entitlement is an extra level of provisioning which enables functionality which would not otherwise be enabled for a particular identity.  For example, access to 'Wifi', or 'VPN' could be considered to be entitlements.  

Entitlements are assigned by groups and are provisioned against systems by way of the account(s).  For example, consider the scenario below:
1. 'Jane Doe' is added to the 'Student' Group
2. The student group is configured such that all members are granted access to the 'Student Wifi' entitlement.
3. The 'Student Wifi' entitlement is provisioned against the 'Active Directory' system.
4. 'Jane Doe' does not yet have an account in the 'Active Directory' system.
5. IAMBing automatically provisions a new account for 'Jane Doe' as 'jdoe' within the 'Active Directory' system, and adds the affiliated entitlement to that account.

* Note that if an identity already has one or more pre-existing active accounts in a system for which an entitlement has been added, all existing accounts within that system will be updated to reflect the new entitlement.
* Note that if an identity already has a pre-existing account which has been disabled in a system for which an entitlement has been added, that account will be re-enabled and updated to reflect the new entitlement.

In addition to automatically provisioned Entitlements, it is also possible (with the right permissions) to manually override an individual user's entitlements.  In these cases, entitlements should have an "Entitlement Sponsor", which is the person who is responsible for allowing that particular identity the additional access afforded by that particular entitlement.  Overridden entitlements can be configured to never expire, or a particular expiration date can be specified once the entitlement is added.

### Affiliations
An affiliation is a role to which a particular identity may be associated.  Affiliations are applied to identity via groups, such that each group may apply one or no affiliations.  For example, the 'Student' group may be configured such that all members of that group gain the 'student' affiliation.  Affiliations, like groups, are cumulative, and any given identity may have several different affiliations.  

### Primary Affiliation
A primary affiliation is the singular affiliation which best describes a particular identity.  Primary affiliations are calculated based on a group hierarchy, which places certain affiliations above and below the others.  For example, a identity might have the following affiliations:

* staff
* student

In this case, if the staff affiliation is ranked higher than the student affiliation, this identity primary affiliation would be 'staff'

Notably, in the event where a identity has multiple accounts within a given system, ALL accounts will be updated to reflect this identity singular primary affiliation.  **It is not possible to have two accounts associated with the same identity, which have different primary affiliations.** 