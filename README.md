# <img src="public/icons/icon_48.png" width="45" align="left"> Salesforce User Switcher

This little Google Chrome extension helps Salesforce admins and developers to log in as another user and test features, permissions and layouts from that user's point of view.

**[Install it from the Chrome Web Store](https://chromewebstore.google.com/detail/salesforce-user-switcher/pbnfaealehoginodoagklmohliobpenb)**

![The extension lists the active users on top of the current Salesforce page](images/switch-users.png)

When you work as a Salesforce administrator in orgs with lots of users you might find it difficult to log in as another user.
You have to navigate Setup with tons of clicks, find the correct user, log in and then find your context again. Not cool...

From now on you can use this little Google Chrome extension, which lets you log in as another user without leaving the Salesforce page you are working on.

Pretty awesome, right? 🥳

## Features

- Lists all active users with a Salesforce or Salesforce Platform license
- Search the list by first name, last name, profile, role or language
- Log in as another user with a single click
- Log out again at any time and automatically get back to the page you came from
- Open a user, profile or role directly in Setup

## Screenshots

![Salesforce after switching to a user who works in German](images/test-as-another-user.png)

![The icons next to user, profile and role open the matching page in Setup](images/open-in-setup.png)

## Remarks

- Admins must be allowed to log in as other users: check Setup > Security > "Login Access Policies" and make sure "Administrators Can Log in as Any User" is enabled
- This extension does not work with Salesforce Professional Edition, because it does not support login access policies
- When you log out as the other user, you might have to log in again yourself. This depends on your org: check Setup > Security > "Session Settings" > "Force relogin after Login-As-User". If it is unchecked, you get straight back to your own session

## Run from source

You need Node.js 22.15 or newer.

```bash
npm ci
npm run release
```

Then open `chrome://extensions`, enable Developer mode, choose "Load unpacked" and select the `build` directory.

## Privacy

This extension talks to your own Salesforce instance and to nothing else. It uses the session cookie of your Salesforce login to query the list of users and stores nothing. There are no servers of ours, no analytics and no tracking.

The full privacy policy is available in [English](privacy-policy/privacy-policy.en.md) and in [German](privacy-policy/datenschutzerklaerung.de.md).

## Contribution

Suggestions and pull requests are highly welcome.

## License

Copyright (C) Anthelion Impact GmbH

This project is licensed under the GNU General Public License v3.0 only, see [LICENSE](LICENSE).
Third-party components keep their own licenses, see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

This project was bootstrapped with [Chrome Extension CLI](https://github.com/dutiyesh/chrome-extension-cli)
