# Hankyeol Kyung · 경한결

I decide what to build by who is stuck, then choose the technology. I work on platform engineering and MLOps at [Asleep](https://www.asleep.ai/en/home) in Seoul, and I like connecting things that were never designed to work together.

Some work you can check for yourself:

- **Transcripts that show what they missed.** An audit I ran on 102 Listener.AI meeting transcripts found structural defects in 90. The app [now says](https://github.com/asleep-ai/listener-ai/pull/198) when part of a recording produced no text.
- **A better summary, at a known price.** I [changed the default model](https://github.com/asleep-ai/listener-ai/pull/261) and kept everyone’s saved choices. Across 11 Korean meetings, LLM judges flagged 22 factual errors, down from 41. Estimated cost rose from $0.039 to $0.052 per meeting.
- **A recording that admits it has stopped.** On iPhone, an alarm could end a night’s recording while the app still said it was tracking. I [reproduced it](https://github.com/asleep-ai/asleep-sdk-react-native/issues/72) four times out of four on one iPhone. Our React Native SDK [now lets an app resume](https://github.com/asleep-ai/asleep-sdk-react-native/pull/73) when it is reopened. Sound in between is still lost.
- **Release notes that draft themselves.** I built a [public GitHub Action](https://github.com/asleep-ai/actions/tree/main/release-notes) that writes the first draft and added it to more than ten company repositories. Each run reports its estimated cost.
- **A service down for over 70 minutes.** I traced a slow OpenClaw migration to one line. Maintainers of the open-source AI agent [merged a reworked fix](https://github.com/openclaw/openclaw/pull/180469) with me as co-author.

At work I also help build [SleepHub](https://www.asleep.ai/product/sleephub), a bedside device that tracks sleep from breathing sounds. Outside work, I build tools that let AI agents work with things I already use, from Markdown notes to a pair of glasses.

[Personal site](https://keenranger.github.io/) · [LinkedIn](https://www.linkedin.com/in/hankyeol-kyung-851282135/) · [ORCID](https://orcid.org/0000-0002-3216-4099) · [X](https://x.com/hankyeolkyung)

## Projects

- **[HealthDrop](https://keenranger.github.io/healthdrop/)** exports Apple Health records as JSON. Its [OpenClaw skill](https://github.com/keenranger/healthdrop-skills) lets you ask questions about sleep, workouts and heart rate.
- **[Gather](https://gatherhome.vercel.app/)**, a home for your AI agents, is a preview that turns a phone, tablet or computer in the room into a hub for the AI you already use. In a test, a photo taken with the unreleased iPhone app reached ChatGPT Dot. Asking aloud on a real phone or tablet is still being tested.
- **[Dots Lens for G2](https://github.com/keenranger/dot-cloud-g2)** is a preview app that links ChatGPT Dot to Even G2 glasses. A message has reached real glasses, and full question-and-reply is still being tested.
- **[Open Wall](https://github.com/keenranger/open-wall)** combines photos taken from different corners of a room into a single view.
- **[4anyone](https://github.com/keenranger/capstone_4anyone)** is an earlier C++ project that chooses when to shift a bicycle’s gears based on pedaling cadence.

## From radio signals to sleep

Before Asleep, I worked on indoor positioning at [TJLABS](https://www.tjlabscorp.com/). My [master’s thesis at Korea University](https://doi.org/10.23186/korea.000000269018.11009.0001379) explored a way to tell whether two people were near each other by comparing the Bluetooth signals their phones picked up. I studied manufacturing systems and design engineering at Northumbria University.

Two questions from papers I co-authored still capture what draws me to this work.

- [How well can we estimate sleep stages from sound when two people share a room?](https://doi.org/10.1016/j.sleep.2025.106533) — Sleep Medicine, 2025
- [Can a smartphone track a car in an underground parking garage?](https://doi.org/10.1109/TITS.2024.3435523) — IEEE Transactions on Intelligent Transportation Systems, 2024

## Writing

- [Agents need control planes, not just prompts](https://keenranger.github.io/writing/agents-need-control-planes/)
- [Frontier labs and the retreat from consumer software](https://keenranger.github.io/writing/frontier-labs-and-consumer-software/)

*transhumanist, human*
