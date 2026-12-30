# Teams meeting transcript: Plan-change redesign, six-week review

Date: Sunday, week 7 after release · 10:00–10:52
Attendees: Dana Levi (Product Manager), Yossi Cohen (Engineering lead), Rina Azoulay (Design lead), Omer Peretz (Data analyst)
Recording and transcription: on

---

**Dana Levi** 10:00
Good morning everyone. Let's give it one more minute, Omer said he's on his way from the other building.

**Yossi Cohen** 10:01
While we wait, does anyone know if the parking on level minus two is open again? I drove around for twenty minutes this morning.

**Rina Azoulay** 10:01
Facilities sent an email on Thursday. Minus two is closed until the end of the month because of the painting. They said to use the lot behind the mall.

**Yossi Cohen** 10:02
Great. Another reason to work from home on Tuesdays.

**Omer Peretz** 10:02
Sorry, sorry. The elevator in building B is stuck again. Okay, I'm here.

**Dana Levi** 10:03
Perfect. So, the agenda for today. One, Omer shares the six-week numbers for the new "Change my plan" flow. Two, we talk about what we see. Three, next steps before the steering review. I also want five minutes at the end for the eSIM activation project, because Legal came back to us on the terms.

**Dana Levi** 10:04
Omer, go ahead.

**Omer Peretz** 10:04
Okay, I'm sharing my screen. Can you see the dashboard?

**Rina Azoulay** 10:04
Yes.

**Omer Peretz** 10:05
So this is the completion rate for digital plan changes in the app. Completion means the customer started a plan change and confirmed it. Before the release it was 60%, stable for about a year. The goal of the redesign was 70%. After six weeks we are at 58.5%.

**Dana Levi** 10:05
So basically flat. A little lower, even.

**Omer Peretz** 10:06
Yes. Within the normal week-to-week movement, I would say. It didn't go up, that's for sure.

**Rina Azoulay** 10:06
I really don't understand it. Users in the usability tests loved the new flow. We ran twelve sessions, and almost everyone finished faster than in the old flow. Fewer screens, clearer buttons. The feedback was very positive.

**Yossi Cohen** 10:07
And on our side the release was clean. Both apps went out on the same day, iPhone and Android. No major incidents, no rollback, nothing in the incident channel.

**Dana Levi** 10:07
Omer, is this number for everyone? All platforms together?

**Omer Peretz** 10:08
Yes, the dashboard shows one completion rate for all app users. I haven't split it yet. The data team is still moving the dashboards to the new reporting tool, so splitting takes a bit more work right now. I can do it this week.

**Dana Levi** 10:08
Please do. What about the SMS code screen? We redesigned it too. Could it slow people down?

**Yossi Cohen** 10:09
The code itself isn't new. We've had it since last year. It takes a few seconds: the customer gets an SMS with a six-digit code and types it in. In the new design, on iPhone the code even fills itself in from the message.

**Dana Levi** 10:09
And on Android?

**Yossi Cohen** 10:10
On Android the customer types it. I'd have to check exactly how it works on our side. It's the standard flow.

**Rina Azoulay** 10:10
In the usability tests we used a prototype, so the code step was a fake screen. We didn't really test it with a real SMS.

**Dana Levi** 10:11
Okay. Noted.

**Rina Azoulay** 10:11
Everything else in the tests was very smooth. People liked the new plan cards the most.

**Dana Levi** 10:12
Okay. So we have a flat number, a clean release, positive tests, and a new code screen we didn't really test. Anything else?

**Yossi Cohen** 10:13
On the engineering side, we have some crash reports on the confirm screen. I saw them in the weekly crash summary. I don't know yet how big it is. I'll send you the latest crash report.

**Dana Levi** 10:13
Please. Rina, anything on the design side?

**Rina Azoulay** 10:14
Only that the brand team wants us to update the colours in the plan cards before the summer campaign. Not related to this, but they asked me to raise it. They want the purple to be a bit lighter.

**Dana Levi** 10:14
Let's take that offline. It's not for this review.

**Rina Azoulay** 10:14
Sure.

**Dana Levi** 10:15
So, my plan. I don't want to decide anything today. I want to collect input from Marketing and Customer Support before the steering review next week. I'll meet them this week.

**Yossi Cohen** 10:15
Makes sense. Marketing already pinged me about adding something to the confirmation screen. I told them to talk to you.

**Dana Levi** 10:16
Yes, Lior sent me a message. We're meeting on Tuesday.

**Omer Peretz** 10:16
Can I suggest we also look at the store and call-centre numbers? If people don't finish in the app, they might go somewhere else.

**Dana Levi** 10:17
Good point. Michal should have the call numbers.

**Dana Levi** 10:17
Okay, last item. eSIM activation. Legal came back on the terms and conditions screen. They want the customer to scroll to the end before the "Accept" button works. Yossi, is that a big change?

**Yossi Cohen** 10:18
Not big. Maybe two days. But I don't love it. Nobody reads the terms anyway.

**Dana Levi** 10:18
Legal requirement, so we do it. I'll open a ticket.

**Rina Azoulay** 10:19
Also, reminder: the team lunch for Noa's birthday is on Wednesday at one. The Italian place downstairs.

**Yossi Cohen** 10:19
I'll be there.

**Dana Levi** 10:20
Great. Thanks everyone.

---

## Action items (from the meeting)
- Omer: send the funnel export to Dana, and split the completion rate when the new reporting tool allows.
- Yossi: send the latest crash report for the plan-change flow.
- Dana: meet Marketing and ask Customer Support for their numbers before the steering review.
- Dana: open a ticket for the eSIM terms screen change.
- Rina: take the plan-card colour request to the brand team.
