---
title: "The Alert Was 10 Hours Late. The Bill Was on Time."
dek: "Google's own docs promised a cost-anomaly warning in 20 to 40 minutes. One builder's arrived nine hours and forty-two minutes late — after C$49,200 was already gone. The bill that followed went to collections."
date: 2026-12-04
image: "/images/the-alert-was-10-hours-late.webp"
---
The interesting thing about a $76,000 cloud bill is not the number. It is the clock.

A bill that size gets explained away easily: someone left a job running, someone skipped the budget alert. This one resists that telling. The builder did set the budget. He did set the alerts — at 50, 80, 100 and 120 percent of actual spend, plus a 100 percent forecast alert. He watched the dashboard. The dashboard said he owed C$0. The alerts arrived after the money was gone, and the only thing that stopped the job that night was his credit card declining a charge.

The meter had no brakes, only a witness — and the witness showed up late.

## What the docs promised

The job was an overnight Gemini 2.5 Flash run on Vertex AI, September 28 into 29. Spending picked up around 10:00pm Eastern. Google's Cost Anomaly docs say the early-signal alert arrives 20 to 40 minutes after the usage, and names the three products driving the spike so you can turn them off. By 10:40pm he should have had a warning.

He got nothing. All night.

Around 5:00am, C$36,302 in startup credits ran out — no email, no "your credits are gone" notice. That is also when spending crossed his C$286 monthly budget. The 50, 80 and 100 percent emails never came.

The first anomaly email arrived at 7:42am — nine hours and forty-two minutes late. It said the spike was $13,572, well below the credits he had. He had already spent C$49,200. And it could not name the product: "Since this is an early detection, there isn't enough data to determine the cause yet."

On his account, "20 to 40 minutes" was an ad.

## The night, hour by hour

He found out because his credit card declined an automatic C$8,600 charge at 11:34am. That decline is what stopped the job; he killed every Vertex AI workload immediately.

Then it got stranger. At 11:40am, the billing console said he owed C$0. At 11:59am he paid the C$8,600, thinking that was the whole overage. The page still said C$0. From 12:44pm to 9:31pm, with every job already off, Google kept charging the card for that morning's usage: C$4,200, C$35,600, C$43,600, and C$47,000.

The 120 percent budget email and the 100 percent forecast email arrived at 1:50pm — two hours and sixteen minutes after he had shut everything off, almost nine hours after spending crossed the budget. The email was timestamped 10:50am, no timezone. It meant Pacific.

The total came to C$75,951. The cash bill, after the credits that would have covered normal compute were gone: C$72,496. Minus the C$8,600 he had already paid, Google still wants C$63,896.

## The safety net rides the same delay

Google's recommended defence is to wire the budget to a Pub/Sub script that turns billing off automatically. The script would have fired on the same delayed data, two hours and sixteen minutes after the full C$75,951 was already spent. A late receipt with a kill switch attached.

That is the mechanism worth understanding, because it is not a bug in one alert. A standard Cloud Billing budget sends emails. It does not cap anything. Google's own documentation says so, and warns of a delay between using a service and the cost showing up in billing — sometimes hours. The alert fires when the cost appears in the billing data, not when the API call happens. The anomaly alert is supposed to be the fast path, the 20-to-40-minute one. On this night it took nine hours and forty-two minutes.

Weeks later, Google shipped the fix: spend caps on Cloud Billing Budgets, generally available in late October. The announcement admits normal budgets make you wait "hours for standard billing pipelines to settle net costs." That is exactly what happened to him.

But the fine print is the story. A spend cap covers one project and one service, for a calendar month. Only four services are eligible: the Gemini API, the Gemini Enterprise Agent Platform (the new name for Vertex AI), Cloud Run, and Cloud Run functions. No VMs, no Kubernetes, no BigQuery, no Cloud SQL. In-flight requests finish and are charged. Persistent resources keep billing. And Google's documentation states the enforcement "isn't instant and any cost overages are billed as normal."

AWS, meanwhile, shipped a project spending limit on September 16 — twelve days before this happened. With that, the job stops at the cap. Without it, you wake up to C$76,000, a dead account, and collections.

## The support loop

Case 75957521 opened September 29, the day it happened, over chat. The agent said they would submit a one-time courtesy adjustment, but first had to wait for the "standard 32-hour billing propagation window" because "the amount displayed is not the final total." That same evening, Billing Support emailed: "We regret to inform you that your account is not eligible for a billing adjustment at this time."

Case 76568409 was the formal adjustment request, opened October 16. Closed the same day. The team called it a "runaway Vertex AI job" and wrote that the account "does not qualify for an adjustment or refund based on our eligibility criteria." Asked what the criteria were, support cited a "holistic review" and said they were "unable to disclose the specific details of the evaluation process." Then they told him to email Collections if he wanted a payment extension.

So he emailed Collections. Collections sent him back to Billing Support. They closed the case again, apologising for "the frustration and confusion" and adding they had "completely exhausted all the avenues available to our support team."

Billing sends you to Collections. Collections sends you back to Billing. Billing apologizes and closes the ticket.

His Google for Startups manager fought for the case internally, and he got a meeting with the account team. They refused to touch the bill — applying credits retroactively "violates the policy." When he pointed out that the docs promise a 20-to-40-minute alert and his took nine and a half hours, they said those are "not hard limits" and the window "can be longer than that."

In November they shut the account down. On the morning of December 4 he got another email, signed Google Collections: the account "may not be reactivated until the full balance is cleared."

## What the thread says back

Two caveats, stated plainly, because they matter.

First, this is one person's account, posted to Reddit's r/googlecloud under the case numbers 75957521 and 76568409. Google has not commented on it. The figures are the author's claims, and the post drew suspicion in the Hacker News thread — commenters ran it through an AI detector that scored it 94 percent AI-generated. That is a fair question to carry. Nobody in the thread argued the mechanism was wrong, though. Other commenters told their own versions of the same night — one described a $25,000 Vertex overage Google refused to adjust; a separate post from about five weeks ago describes a C$71,000 bill arriving overnight under the same alert machinery.

Second, the timeline cuts both ways. Spend caps were not generally available until late October, and the incident happened in September — so the author could not have used the fix that now exists. The fix is real and covers Vertex AI, and it would probably have caught a repeat. But the cap is one service in one project, it does not stop in-flight requests, and Google's own docs say overages are still billed as normal.

The Hacker News thread — 503 points, 298 comments — kept coming back to the same line: an alert is a witness, not a guard. A budget that emails you is a receipt for money already spent.

## The takeaway

For builders, the takeaway is practical, and it is not "set a budget alert." He set one. It fired nine hours late.

The practical version is: never let an overnight AI job run on a billing account whose only brake is a notification. If your provider offers a real cap, set it at the money you can afford to lose, minus about a day of your worst-case spend — because the cap rides the same delayed data and in-flight requests finish anyway. If it does not offer one for the service you are using — and Google's caps still do not cover most of its services — then the brake has to be yours: a separate billing account for experiments, prepaid credits, a key that cannot spend past a number you chose in daylight.

And note what actually stopped the job that night. Not the anomaly alert. Not the budget. Not the kill-switch script Google recommends. A declined credit card.

That is the problem.

Source: [Google sent me to collections: GCP's 20-min AI alert fired 10h late ($76K bill)](https://www.reddit.com/r/googlecloud/comments/1yazk1p/google_sent_me_to_collections_20min_vertex_ai/)
