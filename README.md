# Forum

**Forum helps people decide what software is worth building, agree on what it must accomplish and learn whether it served the people who needed it.**

Forum is a collaborative Product management system in early discovery. Read the [initial Product spec](spec.md) for the proposed roles, open questions and first design assignment.

## Why Forum?

One person can direct agents to produce a substantial piece of software. That person rarely knows everything needed to decide whether it is the right software. A customer knows where work gets difficult. A business expert can recognize a wrong result in seconds. Someone in sales knows what a buyer would pay for. Operations knows what it takes to serve that customer responsibly.

How can those people put their knowledge to work together without making the person directing production responsible for collecting, translating and relaying everything?

## What would count as success?

Imagine a prospect who has to retype 500 locations to prepare a quote. Sales asks for spreadsheet import. Another customer already imports spreadsheets and still spends hours finding errors.

The business lead asks **could both customers finish a quote in one sitting?**

That question gives the team a way to compare two different changes. Suppose they choose to make errors easier to find and defer support for a new spreadsheet format. A colleague who missed the meeting should be able to explain why. Sales should know what it can promise each customer. And when the change passes its checks and Operations clears it for live use, the team still needs to find out whether the customer can finish the quote.

## How Forum and Provost fit together

The idea behind Forum is to keep the original examples, the alternatives people considered, the decisions they made and the results they saw together. Agents could compare accounts, point out disagreements and show the evidence behind their interpretations. People would be able to correct those interpretations and decide what to commit to.

A team should be able to use Forum without [Provost](https://github.com/buwilliams/provost). For teams using both, the orchestrator would choose what to bring into Provost and when to start production. Exploring an idea in Forum would leave existing production commitments unchanged.

## Where the work begins

We're starting with real decisions. Who needed to accomplish what, whose help did they need, and how did they know it worked? The [proposed roles and jobs](spec.md#1-who-has-a-job-to-do) are open to correction. Feature selection, Release planning and implementation come after we understand those jobs.
