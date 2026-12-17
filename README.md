# daily-tracker

A personal mood tracker and daily journal. Built for one person and kept deliberately simple.

## Overview

Each day, record two things:

1. **Mood**: pick one of five colors that matches the day.
2. **One sentence**: answer the daily prompt, *"Describe your day in one sentence."*

On days with more time, you can also add emotion tags and a sentence about your emotions.

Every entry appears on one calendar.

## Features

- **Daily prompt**: the app pops up on the computer every hour from 9 pm to 1 am (at 9, 10, 11, 12, and 1) to ask for the day's entry. The pop-ups stop once that day's entry is filled in. You can also open it any time and fill it in.
- **Day boundary**: anything entered before 6 am counts for the previous day.
- **Mood colors**: choose one of five colors on a scale from green (good) to red (bad).
- **Emotions (optional)**: these fields are not in the pop-up. Fill them in from the app when you have more time that day.
  - **Emotion tags**: pick one or more emotions from a list of tags. Tags are the main way emotions show on the calendar.
    - Default tags: happy, calm, grateful, excited, tired, anxious, sad, frustrated, lonely.
    - You can add your own tags to the list later.
  - **Emotion sentence**: optionally, one sentence about the emotions you felt that day.
- **Calendar**: one combined calendar. Each day is shaded with its mood color and shows its sentence and emotion tags.
- **Edit past days**: you can go back and edit or fill in any past day.

## Platform

The first version is a native Mac app built with SwiftUI.

- **Why a Mac app**: it can run in the background and show the 9 pm–1 am pop-ups on its own. A website can't do that without a separate helper program.
- **Phone later**: SwiftUI code can be largely reused for an iPhone app.
- **Personal use**: it runs on your own Mac, so there's no App Store review or paid developer account.

## Roadmap

1. **Mac app**: the first version.
2. **iPhone app**: later, reusing the SwiftUI code.
