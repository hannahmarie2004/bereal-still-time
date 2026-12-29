# Still Time: PRD

Student project for the BeReal externship on Extern. This is not an official BeReal feature, and no real users have tested it.

## Problem

BeReal sends one alert a day at a random time. If you're busy when it comes, it's easy to forget about it and never post.

## Target User

College students who like BeReal and want to post, but miss the alert because they're in class, at work or with people.

## MAU Success Metrics

- **Primary:** percent of users who post each day, comparing people with the Still Time widget to similar people without it
- **Secondary:** percent of widget taps that lead to a post
- **Secondary:** percent of users still active after 30 days
- **Watch for:** people removing the widget, which would mean it feels like pressure

## Assumptions

- People miss posts because they forget, not only because they don't want to post.
- Enough people will add the widget. I don't know how many have it now.
- The current widget doesn't already remind people to post. BeReal would need to confirm this.

## Non-Goals

- More push alerts
- Changing the random daily time or the rules for late posts
- Streaks, points or rewards

## User Stories

1. As a user who missed the alert, I want to see that I haven't posted yet, so that I remember when I pick up my phone later.
2. As a busy user, I want to tap the widget and go straight to the camera, so that posting is quick.
3. As a user, I want to turn the reminder off, so that I'm in control of my home screen.

## Acceptance Criteria

1. The widget shows "You haven't posted yet" only after that day's alert has gone off.
2. Tapping the widget opens the BeReal camera.
3. The message goes away once the user posts.
4. If the user doesn't post, the message clears when the next day's alert goes off and starts over.
5. The user can turn the reminder off and keep the regular widget.

## Guardrails

- **Authenticity:** no filters or extra editing, and late posts are still marked late.
- **Simplicity:** one short message and one tap.
- **Privacy:** only you see that you haven't posted. Friends aren't told.
- **Positive behavior:** no countdown, streak or guilt in the wording.

The work for each story is in [BACKLOG.md](BACKLOG.md).
