# Hankyeol Kyung · 경한결

I work on platform engineering and MLOps at [Asleep](https://www.asleep.ai/en/home) in Seoul. I build the server behind the sleep coach in [SleepRoutine](https://play.google.com/store/apps/details?id=ai.asleep.android_aaron), a sleep tracker with 50,000+ downloads on Google Play.

## Selected work

- **An OpenClaw service came back online after a migration stalled for over 70 minutes.** I [traced the stall and recovered the installation](https://github.com/openclaw/openclaw/pull/166066). The maintainers [merged a reworked fix](https://github.com/openclaw/openclaw/pull/180469) with me as co-author.
- **46% fewer factual errors in a meeting-summary evaluation.** Across 11 Korean meetings, LLM judges flagged 22 errors with the new model, down from 41. The improvement cost an estimated 1.3¢ more per meeting. I [changed the default](https://github.com/asleep-ai/listener-ai/pull/261) and preserved users’ saved choices.
- **More than ten repositories now draft their own release notes.** I built the [GitHub Action](https://github.com/asleep-ai/actions/tree/main/release-notes) that gives maintainers a first draft from the changes in each release.
- **Meeting readers can see where a transcript is incomplete.** Listener.AI [marks stretches of audio that produced no text](https://github.com/asleep-ai/listener-ai/pull/198), so readers know where to revisit the recording. The change grew out of my audit of 102 transcripts.
- **Sleep tracking can resume after an iPhone alarm interrupts recording.** I [reproduced the interruption](https://github.com/asleep-ai/asleep-sdk-react-native/issues/72) and our React Native SDK now [lets apps resume on reopen](https://github.com/asleep-ai/asleep-sdk-react-native/pull/73). Recording picks up from that point.

At work I also help build [SleepHub](https://www.asleep.ai/product/sleephub), a bedside device that tracks sleep from breathing sounds. Outside work, I build tools that let AI agents work with things I already use, from Markdown notes to a pair of glasses.

[Personal site](https://keenranger.github.io/) · [LinkedIn](https://www.linkedin.com/in/hankyeol-kyung-851282135/) · [ORCID](https://orcid.org/0000-0002-3216-4099) · [X](https://x.com/hankyeolkyung)

## Projects

- **[HealthDrop](https://keenranger.github.io/healthdrop/)** exports Apple Health records as JSON. Its [OpenClaw skill](https://github.com/keenranger/healthdrop-skills) lets you ask questions about sleep, workouts and heart rate.
- **[Gather](https://gatherhome.vercel.app/)** turns a spare phone into your AI’s eyes. Stand it on a shelf and ask, “I’ve got five minutes. Where do I start?” The ChatGPT or Claude you already use takes one look at the room and answers. Free to try in your browser.
- **[Dots Lens for G2](https://github.com/keenranger/dot-cloud-g2)** brings ChatGPT Dot to your Even G2 glasses, so a message can appear right in front of you. The preview starts with a typed question, and you can add voice when you want it.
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
