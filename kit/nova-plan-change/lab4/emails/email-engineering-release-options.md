From: Yossi Cohen (Engineering lead)
To: Dana Levi (Product Manager)
Subject: Release options and limits for automatic code entry

Hi Dana,

Here is what you need for the PRD.

**What we found**
- The old flow kept the chosen plan when the customer left the app. The new Android flow does not. The new iPhone flow does.

**Release**
- We can release to a percentage of Android customers and raise it step by step.
- We can switch the feature off within minutes, without a new app version.
- The crash fix will ship two weeks before this feature.
- We don't release in the last week of a quarter.

**Technical limits**
- The app supports Android 10 and later.
- Automatic entry needs Google Play services. About 3% of our Android customers don't have it. They must be able to type the code.
- The app can read only our verification SMS, not other messages.
- In our tests, the code appeared within 3 seconds after the SMS arrived.
- A code is valid for 5 minutes. After three wrong codes, the customer must ask for a new one. This works today and will not change.
- About 1,700 Android customers a week start a plan change in the app. A very small first group will not tell us much.
- The SMS provider must approve the new message text. This takes about one week.

**What we measure today**
- We record when a customer opens the code screen and when a valid code is entered.
- We don't record when a customer leaves the app, or whether a code was typed or filled in automatically.

**Company standards**
- Every screen works in Hebrew, Arabic and English.
- Accessibility: WCAG 2.1, level AA.

Yossi
