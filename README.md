# CricBuddy

**A cricket companion that follows a live match and tells the fan which matchup to watch, with the evidence behind the call.**

Built and live. A personal project by Hemanth Dasu. The source code is private; I am happy to walk through it in an interview.

## The problem

Many people would like to enjoy cricket, but without context it looks like the same thing again and again. The interest lies in details most viewers never see: this batter scores freely off pace but gets stuck against off-spin, that bowler beats left-handers by angling the ball across them. Experts carry this in their heads. Most fans do not.

## What it does

- Follows selected international matches live: the score, an over-by-over view and a "this over" panel.
- Gives a pre-toss call and judges it against the first eight overs.
- Shows the bowler-against-batter matchups in play, with the record by bowling type and the sample size behind it.
- Answers suggested match questions from its own evidence. Where the evidence does not cover a question, it says so.
- Player and team profiles, bowling plans, and a feedback form.

## A worked example of the sample-size rule

Ishan Kishan, IPL 2021 to 2026, overs 7 to 15: a strike rate of 98 against off-break bowling over 125 balls, against about 147 overall. He was dismissed four times in that sample. That is enough to say he slows down against off-spin and not enough to say he gets out to it, so that is what the call says.

## How it is built

**Calculation and language are separate.** Python computes every figure. The language model (Claude API) receives the evidence in its prompt and may only restate it. It is instructed to give the sample size with every number, to treat one batter against one bowler as history rather than a forecast, and to say what it would need when the evidence does not cover the question. The endpoint caps input length and is rate-limited.

**Small samples are handled in the maths.** A batter is compared with other batters in the same situation, not with a raw average. Estimates built from thin groups are pulled towards a broader figure in proportion to sample size, and anything under a minimum sample is labelled. A dismissal is only called a pattern if it recurs more often than it does for comparable batters and clears a significance bar. Otherwise it is a one-off.

**Format matters.** A Test question uses Test evidence. Limited-overs habits are not carried over.

**No look-ahead.** Models are fitted on earlier seasons and scored on later ones against a plain baseline, and a model that does not clear it does not drive a call. Past matches are replayed over by over, and each call sees only the deliveries before it. Calls with too little evidence are counted as insufficient, not as hits or misses. Calls for a match are written down with a timestamp before play, graded afterwards and never edited.

**Live data is checked before it is trusted.** If the live score and the ball-level data disagree, the app says so and withholds the call. A health endpoint reports each watched match as ok, degraded or down.

**Tested.** Automated tests cover the calculations, the match-state rules and how evidence is presented. They run on every push in GitHub Actions.

## What it is not

Not a betting tool. A call is a probability with its sample size, and thin evidence is said to be thin.

## Why the method travels

The core question is one a bank asks every day: from this customer's history, how likely are they to respond to this offer, and how sure are we? CricBuddy asks it about a batter and a bowler. The steps are the same: collect the history, find the patterns that hold up, make a call, then check it against what happened. Cricket is the test domain because the data is rich, public and changes ball by ball.

## Built with

Python, REST APIs, the Claude API, GitHub Actions, Vercel serverless functions. Ball-by-ball data layer: 37,512 deliveries from 120 internationals, from publicly available sources.

---

Hemanth Dasu · [linkedin.com/in/hemanth-dasu](https://linkedin.com/in/hemanth-dasu)
