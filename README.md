# Hankyeol Kyung · 경한결

I work on platform engineering and MLOps at [Asleep](https://www.asleep.ai/en/home) in Seoul. One question I’ve had to answer is whether fewer factual errors in AI meeting summaries justify a higher cost per meeting.

I changed [Listener.AI’s default summarizer](https://github.com/asleep-ai/listener-ai/pull/261) and kept everyone’s saved choices. In a blind comparison across 11 Korean meetings, LLM judges flagged 22 factual errors with the new model, down from 41. The estimated cost at list prices rose from $0.039 to $0.052 per meeting.

I decide what to build by who is stuck, and I look for ways to save engineers time without losing checks that matter to users. I set up an embedded CI build to reuse validated dependencies when its inputs match, and every run still does the final link and image checks. My [SDK release PR](https://github.com/asleep-ai/asleep-sdk-react-native/pull/88) documents a physical Android test where the app recovered the same sleep session after process termination and uploads continued.

I work on [SleepHub](https://www.asleep.ai/product/sleephub), a bedside device that tracks sleep from breathing sounds. Outside work, I build tools that let AI agents work with things I already use, from Markdown notes to a pair of glasses.

[Personal site](https://keenranger.github.io/) · [LinkedIn](https://www.linkedin.com/in/hankyeol-kyung-851282135/) · [ORCID](https://orcid.org/0000-0002-3216-4099) · [X](https://x.com/hankyeolkyung)

## Projects

- **[HealthDrop](https://keenranger.github.io/healthdrop/)** exports Apple Health records as JSON. Its [OpenClaw skill](https://github.com/keenranger/healthdrop-skills) lets you ask questions about sleep, workouts and heart rate.
- **[Dots Lens for G2](https://github.com/keenranger/dot-cloud-g2)** is a preview of an interface for asking ChatGPT Dot a question and reading its reply on Even G2 glasses.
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
