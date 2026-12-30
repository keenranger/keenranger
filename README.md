# Hankyeol Kyung · 경한결

I build AI systems that understand and interact with the physical world. At [Asleep](https://www.asleep.ai/en/home) in Seoul, I build and run the server behind [SleepRoutine’s sleep coach](https://play.google.com/store/apps/details?id=ai.asleep.android_aaron) and work on voice agents for [SleepHub](https://www.asleep.ai/product/sleephub).

## Selected work

### From radio signals to connected devices

I studied how phones could detect proximity from the Bluetooth signals around them and co-invented a [patented method for verifying contact](https://patents.google.com/patent/US12745964B2/en). At Asleep, I [reverse engineered Bluetooth lighting control](https://keenranger.github.io/projects/#bluetooth-lighting) from an open-source starting point. The lights work without a separate hub. A second product uses the library.

### Designing APIs that tell developers what happened

In [Asleep’s Python library](https://github.com/asleep-ai/pysleep/pull/14), I made the sleep stage calculator return `None` for unavailable breathing metrics so developers can distinguish missing data from zero. In our [React Native SDK v2](https://github.com/asleep-ai/asleep-sdk-react-native/pull/77), I made failed report queries throw an error so apps can distinguish them from an empty list.

### Bringing AI into everyday products

I work on morning reports and device integration for SleepHub. For recorded meetings in Listener.AI, I [separated transcription from summarization](https://github.com/asleep-ai/listener-ai/pull/196) so people can switch speech recognition providers without changing their summarizer. In open source, I [extended LiveKit Agents](https://github.com/livekit/agents/pull/4511) so developers can stream custom LangGraph events alongside model messages.

### Finding what software misses

An iPhone alarm stopped recording while the app still said it was tracking. I [reproduced the failure](https://github.com/asleep-ai/asleep-sdk-react-native/issues/72) and [enabled React Native apps to resume on reopen](https://github.com/asleep-ai/asleep-sdk-react-native/pull/73). After auditing 102 transcripts, I made Listener.AI [show readers where speech went untranscribed](https://github.com/asleep-ai/listener-ai/pull/198).

I also [changed the default summarizer](https://github.com/asleep-ai/listener-ai/pull/261) after a [blind AI evaluation of 11 Korean meetings](https://keenranger.github.io/writing/evaluating-korean-meeting-summaries/) flagged **46% fewer factual errors** with the new model, from 41 to 22, for about a cent more per meeting.

[Personal site](https://keenranger.github.io/) · [LinkedIn](https://www.linkedin.com/in/hankyeol-kyung-851282135/) · [ORCID](https://orcid.org/0000-0002-3216-4099) · [X](https://x.com/hankyeolkyung)

## Projects

- At Asleep, I built and rolled out a [GitHub Action](https://github.com/asleep-ai/actions/tree/main/release-notes) that drafts release notes across more than ten repositories.
- **An OpenClaw service came back online after a migration stalled for over 70 minutes.** I [traced the stall and recovered the installation](https://github.com/openclaw/openclaw/pull/166066). The maintainers [merged a reworked fix](https://github.com/openclaw/openclaw/pull/180469) with me as co-author.
- I built **[HealthDrop](https://keenranger.github.io/healthdrop/)** to export Apple Health records as JSON. Its [OpenClaw skill](https://github.com/keenranger/healthdrop-skills) lets you ask questions about sleep, workouts and heart rate.
- **[Gather](https://gatherhome.vercel.app/)** delivered an iPhone photo to ChatGPT Dot through its test deployment. Dot described the keyboard, cups and cables on the desk. Explore the project.
- **[Dots Lens for G2](https://github.com/keenranger/dot-cloud-g2#quick-start)** put a Codex message in view on Even G2. The preview delivered it through native MCP. Explore the source.
- **[Open Wall](https://github.com/keenranger/open-wall)** combines photos taken from different corners of a room into a single view.
- **[4anyone](https://github.com/keenranger/capstone_4anyone)** is an earlier C++ project that chooses when to shift a bicycle’s gears based on pedaling cadence.

## From radio signals to sleep

Before Asleep, I worked on indoor positioning at [TJLABS](https://www.tjlabscorp.com/). My [master’s thesis at Korea University](https://doi.org/10.23186/korea.000000269018.11009.0001379) examined [Bluetooth contact tracing](https://www.ipnt.or.kr/2021proc/127). I studied manufacturing systems and design engineering at Northumbria University.

Two questions from papers I co-authored still capture what draws me to this work.

- [How well can we estimate sleep stages from sound when two people share a room?](https://doi.org/10.1016/j.sleep.2025.106533) — Sleep Medicine, 2025
- [Can a smartphone track a car in an underground parking garage?](https://doi.org/10.1109/TITS.2024.3435523) — IEEE Transactions on Intelligent Transportation Systems, 2024

## Writing

- [Agents need control planes, not just prompts](https://keenranger.github.io/writing/agents-need-control-planes/)
- [Frontier labs and the retreat from consumer software](https://keenranger.github.io/writing/frontier-labs-and-consumer-software/)

*transhumanist, human*
