# Still Time

**A home screen widget idea for people who miss their BeReal alert.**

BeReal sends one alert a day at a random time. If you're in class or at work when it comes, it's easy to forget and never post. Still Time is a widget that says, "You haven't posted yet. There's still time." It stays up until you post.

Product management project by Hannah Renner for the BeReal externship on Extern, December 2026.

**[Try the clickable prototype →](https://canva.link/gk9g5g8cubokf1y)** · [Read the pitch deck](Still-Time-Pitch-Deck.pdf)

![Four phone screens: you miss the alert, the widget reminds you, you tap it and post, the message goes away](images/deck/04.png)

## The problem

- 40% of BeReal users post within 2 minutes of the alert, so most don't post right away.
- I looked at 88 App Store reviews about the alert. 12 mention bad timing. All 12 are from 2026, and 7 mention school.
- One reviewer wrote, "The 2 minute be real always happens when I'm at school."

I also looked at 116 reviews of Locket's widget. 44 of them love seeing friends on their home screen, which is where the widget idea came from. Review counts are approximate.

## How it works

1. You miss the alert.
2. The widget shows the reminder on your home screen.
3. You tap it, and the BeReal camera opens.
4. You post, and the message goes away.

There are no streaks, countdowns or extra alerts. Late posts are still marked late, and you can turn the reminder off.

![The widget on a phone's home screen after a missed alert](images/prototype/03.png)

## What I'd measure

| Question | Metric |
|---|---|
| Does it work? | Percent of users who post each day, with and without the widget |
| Does tapping it lead to a post? | Percent of widget taps that end in a post |
| Does it feel like pressure? | How many people remove the widget |

## Planning the work

The [PRD](PRD.md) lives in Confluence, and its user stories are cards on a Jira board. The [backlog](BACKLOG.md) lists each card and how you'd know it's done.

![Jira board with seven Still Time cards in To Do, In Progress and In Review](images/planning/jira-board.png)

## What's tested and what isn't

The problem comes from real App Store reviews. **No real users have tried the widget yet.** I ran a simulated focus group with made-up participants to look for weak spots, and it pointed to the post button and the off switch.

My recommendation is to refine it: fix those two things, then ask at least five real people why they last missed a post. If they forgot, Still Time could help. If they didn't want to post, I'd rethink the idea.

## What's in this repo

| File | Contents |
|---|---|
| [`Still-Time-Pitch-Deck.pdf`](Still-Time-Pitch-Deck.pdf) | Pitch deck (7 slides) |
| [`Still-Time-Prototype.pdf`](Still-Time-Prototype.pdf) | All 10 prototype screens |
| [`Still-Time-Prototype.pptx`](Still-Time-Prototype.pptx) | Clickable version to download |
| [`PRD.md`](PRD.md) | Product requirements: problem, users, metrics, stories and guardrails |
| [`BACKLOG.md`](BACKLOG.md) | The seven Jira cards |
| [`images/`](images/) | Each slide and screen, plus the Jira board, as an image |

Made with Canva, Figma, Jira and Confluence. AI helped with this project and made the Jira cards and Confluence page from my PRD. This is a student project, not an official BeReal feature.
