<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7567D8,100:B8AFF5&height=220&section=header&text=MindPatch&fontSize=64&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Digital%20Detox%20%26%20Wellness%20Planner&descAlignY=58" width="100%" alt="MindPatch - Digital Detox and Wellness Planner" />

<img src="https://readme-typing-svg.demolab.com?font=Manrope&weight=700&size=22&duration=3000&pause=900&color=7567D8&center=true&vCenter=true&width=650&lines=Pause.+Reflect.+Reset.;Check+in+with+your+mood;Notice+your+screen-time+habits;Take+small%2C+gentle+breaks" alt="Pause. Reflect. Reset." />

[![Prototype](https://img.shields.io/badge/Prototype-Figma%20Make-8B5CF6?style=for-the-badge)](https://www.figma.com/make/ovWSQCblKycLgtytdJL6Eq/MindPatch-Wellness-App?t=IqVOlTEmxcRWHriQ-20&fullscreen=1)
[![Assessment](https://img.shields.io/badge/IBCP-AI%20Summative-7567D8?style=for-the-badge)](#-project-information)
[![Logic](https://img.shields.io/badge/AI-Rule--Based%20Simulation-64748B?style=for-the-badge)](#-how-the-planner-works)

</div>

---

## 📌 Project Overview

**MindPatch** is a student-centered digital wellness planner prototype that encourages mindful screen use and healthy daily routines. It brings mood reflection, screen-time awareness, gentle break recommendations, gratitude journaling and habit tracking into one simple experience.

Instead of asking users to completely avoid technology, MindPatch encourages small, realistic steps toward a more balanced digital routine. The planner uses **simulated, rule-based AI logic** to produce suggestions from user inputs. It is a prototype for wellness reflection, not a medical or diagnostic tool.

## 🎯 Problem Statement

Students use digital devices for learning, communication and entertainment. When screen use becomes unplanned, it can be difficult to reflect on digital habits and decide when to take a break.

> **Design question:** How might a simple, calming digital wellness planner help students reflect on their mood and screen-time habits and encourage manageable digital breaks?

## 👥 Intended Users

- Students and young people who use screens for study and leisure
- Users who want to become more aware of their daily screen-time routines
- Users who prefer simple, encouraging wellness prompts and habit tracking

## ✨ Core Features

| Feature | What it does |
|---|---|
| 🙂 **Mood Logging** | Records a mood check-in for self-reflection |
| 📱 **Screen-Time Dashboard** | Shows user-entered screen time with visual summaries |
| 🧠 **Simulated AI Detox Planner** | Applies input-based rules to suggest gentle screen breaks |
| 📔 **Gratitude Journal** | Provides a space to record gratitude notes |
| 🌱 **Habit Tracker & Rewards** | Tracks completions, streaks and badges |
| 🏡 **Home Dashboard** *(additional)* | Brings key daily information and a wellness tip together |
| 📈 **Insights Dashboard** *(additional)* | Visualizes mood and screen-time patterns over time |
| 💡 **Daily Well-being Suggestions** | Offers optional ideas for breaks and balanced routines |

## 🔗 Project Links & Deliverables

| Resource | Description |
|---|---|
| [**Interactive Prototype (Figma Make)**](https://www.figma.com/make/ovWSQCblKycLgtytdJL6Eq/MindPatch-Wellness-App?t=IqVOlTEmxcRWHriQ-20&fullscreen=1) | Explore the clickable app prototype |
| [**User Survey (Google Forms)**](https://forms.gle/NUQDFzHpYPGiYjPBA) | Feedback on the added dashboard features |
| [**Survey Responses (Google Sheets)**](https://docs.google.com/spreadsheets/d/1Kc1R_oIP2BcGSQfbMoGoNwogXYsIFUOeDBGEoC_ADZs/edit?usp=sharing) | Review submitted responses |
| [**Storyboard (Canva)**](https://canva.link/6ogod2xiied6re7) | App screens and feature flow |
| [**Research Document**](MindPatch_Research.md) | Background, methodology, evaluation plan and limitations |
| [**5-Day Log Simulation (Excel)**](MindPatch_5_Day_Log_Simulation.xlsx) | Illustrative five-day dataset |

## 🧠 How the Planner Works

MindPatch's planner is a **rule-based simulation**. It checks user-entered information against conditions and shows a suitable general suggestion. It does not call a live AI model.

**Inputs:** mood rating (1–5), screen time (minutes), schedule note (optional), preferred break style and the number of recorded days.

*The recommendations are illustrative and are not clinically validated.*

## 🧪 Five-Day Log Simulation

The workbook is a **sample simulation** showing how MindPatch records a short sequence of entries, including mood check-ins, screen time, routine notes, planner suggestions, gratitude examples, habit streaks and a summary.

> **Note:** These entries are simulated examples, not real user feedback, app usage or user testing.

## 📝 User Research & Evaluation

A survey gathers feedback on the Home and Insights Dashboards, covering usefulness, preferred information, progress indicators, charts and ease of use.

<details>
<summary><b>▶ Click to view suggested testing tasks</b></summary>

1. Record a mood
2. Enter screen-time information
3. View and understand a detox suggestion
4. Add a gratitude entry
5. Mark a habit as completed
6. Locate the Home Dashboard
7. Interpret an Insights Dashboard chart

</details>

Evaluation considers usability, navigation, clarity, relevance, accessibility and suggested improvements.

## 🛠️ Technology

| Tool | Purpose |
|---|---|
| **Python** | Programming language |
| **Streamlit** | App interface |
| **Pandas** | Data handling |
| **Plotly** | Interactive charts |
| **Figma Make** | Mobile prototype |

## 🚀 Run the App Locally

<details>
<summary><b>▶ Click to view setup steps</b></summary>

1. Install Python.
2. Download this repository using the green **Code** button, then extract it.
3. Open a terminal in the project folder.
4. Install the requirements: `pip install -r requirements.txt`
5. Start the app: `streamlit run app.py`
6. Open the local address shown in the terminal.

</details>

## 🔐 Privacy, Safety & Limitations

- Screen time is entered manually and may not be exact.
- The planner uses simulated rule-based logic, not a live AI model.
- Mood entries are subjective and do not establish medical conclusions.
- Charts show recorded patterns and do not prove causation.
- Recommendations are general, optional wellness prompts.
- MindPatch does not diagnose or treat mental-health conditions and does not replace professional support.
- Mood and journal entries are personal, so stored data should be handled carefully.

## 🌱 Future Improvements

- Improve the clarity and accessibility of dashboard charts
- Refine recommendation rules using genuine feedback
- Add clearer controls for reviewing and deleting entries
- Improve the adaptive insight display
- Conduct and document further usability testing

## 📚 Research References

- [WHO: Adolescent mental health](https://www.who.int/news-room/fact-sheets/detail/adolescent-mental-health)
- [UNICEF: The State of the World's Children 2021](https://www.unicef.org/reports/state-worlds-children-2021)
- [NIMH: Child and Adolescent Mental Health](https://www.nimh.nih.gov/health/topics/child-and-adolescent-mental-health)
- [Apple Support: Screen Time](https://support.apple.com/en-us/108806)
- [Google Help: Digital Wellbeing](https://support.google.com/android/answer/9346420)

## 👨‍🎓 Project Information

| Field | Details |
|---|---|
| **Project Name** | MindPatch: Digital Detox & Wellness Planner |
| **Student** | Mohammed Saif |
| **Registration Number** | 1000409 |
| **School** | Jain Vidyalaya IB World School |
| **Programme** | IB Career-related Programme (IBCP) |
| **Assessment** | From Empathy to Execution: Designing a User-Centered AI Digital Solution Prototype |
| **Subject / CRS** | Artificial Intelligence |

## 🙏 Acknowledgement

MindPatch was developed as an academic prototype to apply user-centered design, research, iterative thinking and AI-related logic to a practical digital wellness challenge.

---

<div align="center">

### 🌿 A small pause can make room for a more mindful day.

*Designed and documented by Mohammed Saif, Jain Vidyalaya IB World School.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:B8AFF5,100:7567D8&height=120&section=footer" width="100%" alt="" />

</div>
