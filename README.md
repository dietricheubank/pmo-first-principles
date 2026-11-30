# PMO First Principles

[![Curriculum and assessment tests](https://github.com/dietricheubank/pmo-first-principles/actions/workflows/test.yml/badge.svg)](https://github.com/dietricheubank/pmo-first-principles/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A free, ten-lesson course in project management for people who lead work without "project manager" in their title.

**The decision it supports:** what does a team that runs projects need to get better at first? Most people who lead projects never had training, and most courses assume a certification track. This one goes from a vague request to a measurable, well-governed outcome in ten short lessons, then a self-assessment points the team at its weakest areas.

[![The course: lesson list, a fictional scenario and a practice exercise](docs/images/course.png)](https://dietricheubank.github.io/pmo-first-principles/)

**[Open the course](https://dietricheubank.github.io/pmo-first-principles/)**. No account, no tracking; progress stays in your browser.

## What's in it

1. Projects and outcomes
2. The sponsor and the charter
3. Stakeholders and communication
4. Scope and deliverables
5. Schedule and dependencies
6. Capacity and resources
7. Risks, issues, assumptions, decisions
8. Execution and transparent status
9. Change control and governance
10. Transition, closure and benefits

Each lesson has a fictional scenario, a practice exercise and a knowledge check. Alongside them:

- **[Templates](templates/)** for the charter, stakeholder plan, milestone plan, RAID log, status report, change request and operational handoff.
- **A [capstone scenario](examples/capstone-scenario.md)** with a [ten-dimension rubric](instructor/capstone-rubric.md), a better test of applied skill than multiple choice.
- **A [facilitator guide](instructor/README.md)** for running it as a workshop.
- **A team self-assessment** across eight domains, which names the three to work on first.

## Quick start

```bash
git clone https://github.com/dietricheubank/pmo-first-principles.git
cd pmo-first-principles
python -m http.server 8000          # then open http://localhost:8000
python assess.py examples/team-assessment.json
python -m unittest discover -s tests -v
```

```text
$ python assess.py examples/team-assessment.json
{
  "average": 2.62,
  "stage": "Developing",
  "focus": [
    {"domain": "Capacity", "score": 2, "recommendation": "Review competing demand with actual role availability."},
    {"domain": "Governance", "score": 2, "recommendation": "Establish proportionate approval and change control."},
    {"domain": "Planning", "score": 2, "recommendation": "Define deliverables, milestones and dependency owners."}
  ]
}
```

Lessons live in [`lessons.json`](lessons.json) and the tests check that all ten lessons are complete and every knowledge check has a valid answer.

## Origin and limits

I built project management enablement resources at The Ohio State University. **This is newly written material**, not a reproduction of university-owned courses, slides, files or official standards, and no affiliation or endorsement is implied. The completion badge is informal, not a credential. Scenarios and examples are invented.

## How I built this

The lesson sequence and the judgment calls come from my own years leading portfolio and PMO work. I use AI assistants, including Claude, to draft lessons, code, tests and documentation, and the tests run on every change.

## License

[MIT](LICENSE). Third-party trademarks are excluded.
