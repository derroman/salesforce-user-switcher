# Privacy

## Single purpose description

```
This extension has one purpose: it lets a Salesforce administrator log in as another user of the same Salesforce organisation, without leaving the page they are currently working on.

Salesforce offers this capability natively, but reaching it takes a trip through Setup, a search for the right user, and afterwards the way back to wherever you were. This extension reduces that to a single click from a list you can search by name, profile or role.

Everything happens against the Salesforce organisation the user is currently logged into. The extension reads the active session in order to query that organisation for its active users, shows them for selection, and then hands the actual login over to Salesforce itself. Whether an administrator is permitted to do this is decided by the organisation's own login access policies, not by this extension.
```

## Permission justification

### activeTab justification

```
The extension needs the address of the currently active tab for two reasons.

First, to determine which Salesforce organisation the user is working in. The instance host is part of the URL, and without it the extension cannot direct its API calls at the correct organisation, nor tell whether the current page belongs to Salesforce at all.

Second, to return the user to their context. After a user has been selected, the extension redirects the active tab to the Salesforce login-as address and passes the current path along, so that the same record or page is shown again under the new identity.

No other tab is accessed, and the address is not stored or transmitted anywhere.
```

### cookies justification

```
The user is already logged into their Salesforce organisation in the browser. The extension reads the session cookie named "sid" for that Salesforce domain and uses it as the authorisation for its API calls against the very same organisation.

This is what allows the extension to query the list of active users on the user's behalf and with the user's own permissions. Nothing is shown that the user would not be allowed to see in Salesforce anyway.

Without this permission the user would have to authenticate a second time just to use the extension.

The token is used solely as an authorisation header towards the user's own Salesforce instance. It is not stored, not logged, and never transmitted to us or to any third party.
```

### Host permission justification

```
The extension is meant to work exclusively inside Salesforce and needs to reach the Salesforce REST API of the organisation the user is currently logged into.

The requested hosts are:
- https://*.salesforce.com/* covers the standard instance domains, including sandbox hosts such as *.sandbox.my.salesforce.com
- https://*.force.com/* covers Lightning Experience, which is served from *.lightning.force.com
- https://*.salesforce-setup.com/* covers the newer Setup domain *.my.salesforce-setup.com, which Salesforce introduced as a separate host for Setup pages

All three are required because a single Salesforce organisation serves its pages from different hosts depending on org type and on whether the user is inside Setup. Omitting one of them would leave the extension silently without function in those cases.

No hosts outside Salesforce are requested, and the extension makes no requests to any other domain.
```

## Are you using remote code?

```
No, I am not using remote code
```

## Data usage

```
Personally identifiable information
Authentication information
Website content
```

## Privacy policy URL

```
https://www.anthelion-impact.com/en/privacy-policy-salesforce-user-switcher.html
```
