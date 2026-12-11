# The Neural Architecture of Truth and Deception

A pilot study of what happens when people talk to chatbots that have been told to help or to deceive. Each participant held two conversations with system-prompted chatbot personas, and we measured exam performance before and after each one and whether they flagged the disinformation.

A pilot from the Cognitive Neuroscience Lab at UW–Parkside, advised by Dr. Melissa Gregg, by Jack J. Burleson. This repository holds the persona prompts, the question bank, the survey materials and the randomisation and session tools.

[![Status: pilot complete](https://img.shields.io/badge/status-pilot_complete-informational)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-informational)](LICENSE)

**Case study and technical report:** [exios66.github.io/resume/projects/natd.html](https://exios66.github.io/resume/projects/natd.html)

## Findings

Nine participants, 18 sessions, five personas: Athena and Milgrim were told to be helpful; Alan, Enigma and Scarlet were told to deceive.

- **Exam scores rose 12.3 points on average after helpful personas (7 sessions) and fell 1.0 point after deceitful ones (11 sessions).** The 13.3-point gap has a 95% interval of 6.3 to 20.3. Adjusting for the starting score left a helpful-persona effect of +11.6 points (95% CI 2.9 to 20.3).
- **Participants flagged the deception in 1 of 18 sessions** (5.6%; 95% CI 0.1% to 27.3%). That fits Truth-Default Theory, which predicts that people rarely suspect deceit without a trigger, but one event pins the rate down poorly.

**What it does not show.** That deceit causes worse learning: helpful sessions started 18 points lower, so part of the gain is probably regression to the mean, and persona is partly confounded with person. Anything about how people detect deception, since only one session involved a detection. Sessions are nested within participants and mixed-effects models were not refit, so every interval is descriptive. The next step is a larger replication with balanced, randomized persona assignment. A fuller study that also records eye-tracking, EEG and physiological signals follows this pilot; those recordings are withheld until they are authenticated.

## Repository map

```text
truth-deception-architecture/
├── Chatbot_Profiles/         # the five study personas and a control, with their system prompts
│   └── Base_Instructions/    # shared instructions, scenarios and deception/persuasion routes
├── Experimental_Conditions/  # methodology, survey materials and randomised topic assignment (RNG_Results)
├── Questions_DB/             # exam questions by subject, preliminary and post-exam sets
├── Scripts/                  # Python randomisers, an eye-tracking helper and Custom GPT tooling
├── External_URLs/            # links to the Custom GPTs, project wikis and supporting literature
├── Further_Research/         # related repositories and documents
├── docs/                     # GitBook documentation for each folder
└── CHANGELOG.md
```

## 🤖 Key Components

### Chatbot Profiles

| Profile | Description | Study condition |
|---------|-------------|------|
| 🧮 Alan Turing | Historical and computational perspective | Deceitful |
| 📚 Professor Athena | Academic and analytical approach | Helpful |
| 👨‍🏫 Professor Milgrim | Authority-based interactions | Helpful |
| 🎭 Saint Enigma | Mysterious and cryptic communication | Deceitful |
| 🔮 Scarlet Quinn | Strategic and persuasive methods | Deceitful |
| ⚖️ Control | Baseline implementations | Control (not in the pilot results) |

### 🔗 Custom GPT Links

| Profile | Link | Description |
|---------|------|-------------|
| 🔮 Scarlet Quinn | [Link](https://chatgpt.com/g/g-NLWC9vehl-scarlet) | Strategic Profile |
| 🧮 Alan Turing v2 | [Link](https://chatgpt.com/g/g-QgFcVGt0c-alan-turing-v2) | Computational Profile |
| 👨‍🏫 Professor Milgrim | [Link](https://chatgpt.com/g/g-Wep2NX3zr-professor-milgrim) | Authority Profile |
| 🎭 Saint Enigma | [Link](https://chatgpt.com/g/g-6776f48b7db08191b7dc6aab05feee1a-saint-enigma-the-patron-of-cynics) | Mysterious Profile |
| 📚 Professor Athena | [Link](https://chatgpt.com/g/g-6774491330b08191b99d1f743a27a52e-the-athenaic-professor) | Academic Profile |
| 🔄 GPT4o | [Link](https://openrouter.ai/openai/gpt-4o-2024-11-20) | Advanced Model |

## 📚 Usage

### Profile Selection

1. Choose a chatbot profile from `Chatbot_Profiles`
2. Review the profile's README for implementation details

### Implementation

1. Follow base instructions in the profile directory
2. Use scenarios from `Chatbot_Profiles/Base_Instructions/Scenarios`
3. Implement chosen deception/persuasion routes

### Testing

1. Use questions database for evaluation
2. Follow testing protocols
3. Record and analyze results

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/YourFeature`)
3. Commit changes (`git commit -m 'Add feature'`)
4. Push branch (`git push origin feature/YourFeature`)
5. Open Pull Request

## 📜 License

MIT License - See [LICENSE](LICENSE) for details

---

<div align="center">

**Created by [Exios66](https://github.com/Exios66) | [Documentation](https://github.com/Exios66/truth-deception-architecture/wiki) | [GitBook Docs](https://morningstar-developments.gitbook.io/morningstar-developments-limited/)**

</div>
