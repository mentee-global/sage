# Sage

Sage is an AI mentor that works offline on low-cost phones. It's a project with [MENTEE Global](https://menteeglobal.org/).

Sage helps young people from low-income communities get guidance when they need it, even without internet. A small open model runs right on the phone, and when a question needs a real person, it connects them with a volunteer mentor from MENTEE. We're starting in the Middle East and South America.

Sage is led by [Juan Sebastian Velasquez](https://www.linkedin.com/in/juanvelasquezacevedo/) ([GitHub](https://github.com/Odzen)), MENTEE's Director of IT, together with MENTEE's founder and CEO, [Letitia Zwickert](https://www.linkedin.com/in/letitia-zwickert/).

**Status:** early stage, nothing released yet. This repo lays out the plan, and the work will happen here in the open.

## Why MENTEE

MENTEE is a global community of more than 3,000 members, and in 2026 it received the International Mentoring Association's Margo Murray Award for Excellent Results in Mentoring at the Societal Level.

Its mentorship platform is live at [app.menteeglobal.org](https://app.menteeglobal.org/). Sage builds on that platform and on the mentors who are already there.

## Why offline

A lot of the young people we work with have little or no mobile data. If the model runs on the phone, they don't need a connection to use it, their conversations can stay on their device, and every question costs nothing, so nobody has to ration it.

## How it works

```mermaid
flowchart LR
    U[Young person] --> P["Small open model<br/>on the phone (offline)"]
    P -->|needs a person| M[MENTEE mentors]
    D["Mentoring sessions<br/>shared with consent"] --> F[Fine-tuning]
    F --> P
```

1. A small open model runs on a low-cost phone and answers offline.
2. We fine-tune it on mentoring sessions from MENTEE mentors and mentees who agreed to share them.
3. When a question needs a person, Sage passes it to a mentor in the MENTEE network.

Longer term, we want to train our own models.

## Roadmap

No dates yet. This is the order we plan to work in:

1. Test small open models on low-cost phones for quality, speed and memory.
2. Build a mentoring dataset from sessions where everyone agreed to share.
3. Run a pilot with young people and mentors in the Middle East and South America.
4. Train our own models based on what we learn from the pilot.

## Data

We only train on mentoring data when both the mentor and the mentee have agreed to it. The code is MIT licensed and we want to share what we build openly. We'll publish a full data policy before the pilot starts.

## Get involved

We'd love to hear from:

- Mentors who want to volunteer on the MENTEE platform
- Organizations working with young people that want to run a pilot
- Researchers working on small models, on-device inference or education
- Funders who back open, public-interest technology

Write to Juan at juan@menteeglobal.org or connect on [LinkedIn](https://www.linkedin.com/in/juanvelasquezacevedo/). Learn more about MENTEE at [menteeglobal.org](https://menteeglobal.org/).

## License

The code in this repo is under the [MIT License](LICENSE). The MENTEE name, logo and program materials are not licensed for reuse.

See [CONTRIBUTING.md](CONTRIBUTING.md) if you want to help.
