# Test instructions

```
Testing this extension requires a Salesforce organisation, because it works exclusively inside Salesforce and does nothing on any other page.

A free Salesforce Developer Edition org is sufficient and can be created at https://developer.salesforce.com/signup within a few minutes. The account used for testing has to be a System Administrator, which is the case by default in a fresh Developer Edition org.

One setting has to be enabled before the extension can do anything, and it is switched off by default:

1. In Salesforce, open Setup
2. Go to Security > Login Access Policies
3. Enable "Administrators Can Log in as Any User" and save

Steps to test:

1. Log into the Salesforce org and open any Lightning page, for example a record or the home page
2. Click the extension icon in the browser toolbar
3. The popup lists the active users of the organisation. A fresh Developer Edition org contains a small number of users; more can be created under Setup > Users
4. Optionally type into the search field to filter the list by first name, last name, profile or role
5. Click a user. The tab switches to that user's session and stays on the page you came from
6. To return, use the "Log out" link Salesforce displays at the top of the page

If the popup reports that this is not a Salesforce page, the current tab is not on a Salesforce domain. The extension is deliberately limited to Salesforce hosts and stays inactive everywhere else.
```
