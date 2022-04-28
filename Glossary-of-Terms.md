The following reflect a glossary of common terms which are used across the IAMBing System:

### Identities
Identities are generally considered to be people who exist in the real world, with names (First Name / Last Name), and other attributes / unique identifiers.  While a identity will likely have numerous accounts across a wide variety of systems, the same identity should never exist more than once within the IAMBing system.  

In certain scenarios, a "identity" may be created to reflect a department or some alternative entity which does not reflect an actual person.  While this implementation of the identity functionality is not encouraged, it may be necessary to retain compatibility with department level "shared" accounts which should not inherit the entitlements of any individual within that particular department.  Example: the "artdepartment" and "artdepartment@binghamton.edu" accounts may be tied to an "Art Department" identity, which is specifically created maintain and track those particular accounts.

### Sponsored Identities
A identity may become 'sponsored', in the event where that identity is specifically tied to some other identity for sponsorship.  For example, in the situation where there exists an 'Art Department' identity, it may be preferred that the 'Art Department' identity be sponsored by the 'Jane Doe' identity (in this case an actual person).

While a identity can only be **sponsored** by a single identity, a given identity may **sponsor** several different identity.    

### Systems
A system is an entity into which an account may be provisioned, and identity may log into.  The following are some examples of Systems:
* Active Directory
* Google Workspaces
* myBinghamton
* XTender

### Accounts
An account is a identity identity, as it may be provisioned within a particular system.  For example, the identity "Jane Doe" might have the following accounts within the following systems:
* Active Directory - jdoe, jdoe1
* Google Workspaces - jdoe@binghamton.edu, jdoe1@binghamton.edu
* myBinghamton - B0012345
* XTender - jdoe

Notably, a identity may have one or more accounts in any particular system, though best practices suggest that this should be limited to a single account per system if possible.

### Groups
A group is a collection of identity who meet a similar set of criteria.  Groups fall into the following two categories:
* Automatically Provisioned Groups - These are groups for whom the population of identity contained therein can only be programatically modified by way of exposed APIs.  
* Manually Managed Groups - These are groups for whom the population can be manually modified.

### Entitlements
An entitlement is an extra level of provisioning which enables functionality which would not otherwise be enabled for a particular identity.  For example, access to 'Wifi', or 'VPN' could be considered to be entitlements.  

Entitlements are assigned by groups and are provisioned against systems by way of the account(s).  For example, consider the scenario below:
1. 'Jane Doe' is added to the 'Student' Group
2. The student group is configured such that all members are granted access to the 'Student Wifi' entitlement.
3. The 'Student Wifi' entitlement is provisioned against the 'Active Directory' system.
4. 'Jane Doe' does not yet have an account in the 'Active Directory' system.
5. IAMBing automatically provisions a new account for 'Jane Doe' as 'jdoe' within the 'Active Directory' system, and adds the affiliated entitlement to that account.

* Note that if a identity already has one or more pre-existing active accounts in a system for which an entitlement has been added, all existing accounts within that system will be updated to reflect the new entitlement.
* Note that if a identity already has a pre-existing account which has been disabled in a system for which an entitlement has been added, that account will be re-enabled and updated to reflect the new entitlement.

For more information about Entitlements, visit the [Understanding Entitlements](Understanding-Entitlements) document within this wiki.

### Affiliations
An affiliation is a role to which a particular identity may be associated.  Affiliations are applied to identity via groups, such that each group may apply one or no affiliations.  For example, the 'Student' group may be configured such that all members of that group gain the 'student' affiliation.  Affiliations, like groups, are cumulative, and any given identity may have several different affiliations.  

### Primary Affiliation
A primary affiliation is the singular affiliation which best describes a particular identity.  Primary affiliations are calculated based on a group hierarchy, which places certain affiliations above and below the others.  For example, a identity might have the following affiliations:

* staff
* student

In this case, if the staff affiliation is ranked higher than the student affiliation, this identity primary affiliation would be 'staff'

Notably, in the event where a identity has multiple accounts within a given system, ALL accounts will be updated to reflect this identity singular primary affiliation.  **It is not possible to have two accounts associated with the same identity, which have different primary affiliations.** 