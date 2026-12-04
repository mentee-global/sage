# Sage

Sage is an offline AI mentor for low-cost phones, built by [MENTEE Global](https://menteeglobal.org/).

It is for young people (not children) from low-income communities. It pairs a small open model that runs on the phone with MENTEE's network of human volunteer mentors. Deployment starts in the Middle East and South America.

Sage is led by [Juan Sebastian Velasquez](https://github.com/Odzen), MENTEE's Director of IT, built in partnership with MENTEE Global and its founder and CEO, Letitia Zwickert.

**Status: pre-launch, early stage.** There is no release yet. This repository describes the plan and is where the work will happen in the open.

## Why MENTEE

Sage is not starting from zero. MENTEE, led by founder and CEO Letitia Zwickert, runs a global mentorship community and received the International Mentoring Association's 2026 Margo Murray Award for Excellent Results in Mentoring at the Societal Level.

Its mentorship platform is already in production at [app.menteeglobal.org](https://app.menteeglobal.org/), with more than 900 accounts and over 700 verified users.

Sage builds on that platform and on the mentors who already use it.

## Why local and offline

- **No mobile data needed.** Many of the young people we work with have limited or no data. The model runs on the phone.
- **Privacy.** Conversations can stay on the device.
- **Zero cost per query.** No cloud inference bill, so usage does not have to be rationed.

## How it works

```mermaid
flowchart LR
    U[Young person] --> P["Small open model<br/>on the phone (offline)"]
    P -->|needs a person| M[MENTEE human mentors]
    D["Mentoring sessions<br/>shared with consent"] --> F[Fine-tuning]
    F --> P
```

1. A small open model runs on a low-cost phone and answers offline.
2. The model is fine-tuned on mentoring data from MENTEE mentors and mentees who gave consent.
3. When a question needs a person, Sage hands off to a human mentor in the MENTEE network.

Over the long term we plan to train our own models.

## Roadmap

No dates are promised. Phases, in order:

1. **Evaluate candidate models.** Test small open models on low-cost phones for quality, speed, and memory.
2. **Consented mentoring dataset.** Build a dataset from mentoring sessions where everyone involved agreed to share.
3. **Pilot.** Run with young people and mentors in the Middle East and South America.
4. **Our own models.** Train models on what we learn from the pilot.

## Data

- **Consent first.** Mentoring data is used for training only when the mentor and mentee have agreed to it.
- **Open by default.** Code is MIT. We aim to share what we build openly.
- We will publish a full data policy before the pilot starts.

## Partner with us

We are looking for:

- **Mentors** who want to volunteer on the MENTEE platform.
- **Organizations** that work with young people and want to run a pilot.
- **Researchers** in small models, on-device inference, or education.
- **Funders** who support open, public-interest technology.

Reach us through [menteeglobal.org](https://menteeglobal.org/) or at global@menteeglobal.org.

## License

The code in this repository is available under the [MIT License](LICENSE). The MENTEE name, logo, and program materials are not licensed for reuse.

See [CONTRIBUTING.md](CONTRIBUTING.md) to get involved.
