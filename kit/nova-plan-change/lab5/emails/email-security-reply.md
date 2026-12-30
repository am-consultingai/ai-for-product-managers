From: Avi Ben-David (Security lead)
To: Dana Levi (Product Manager)
Subject: RE: Can you review the PRD for automatic code entry?

Hi Dana,

Thanks for asking before the build. Automatic code entry is fine with us. The SMS code stays, and that is what matters.

We approve on one condition. In last year's fraud incident, thieves replaced the customer's SIM and received the customer's messages. After a SIM replacement, our code goes to the thief's phone, so the code protects nobody.

Our recommendation: block plan changes in the app for 24 hours after a SIM replacement. In last year's cases, customers noticed the problem within a day.

We can tell the app when a SIM was last replaced, on Android and iPhone. Yossi says the block takes about two days and fits in the same release.

Please tell us in the PRD how you will handle this.

Avi
