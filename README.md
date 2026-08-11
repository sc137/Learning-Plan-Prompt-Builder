# Personal Technology Learning Plan Prompt Builder

An interactive, single-page web application designed to help emeritus scholars construct highly customized, pedagogically structured prompts. These prompts instruct Generative AI tools (such as Gemini, Claude, or ChatGPT) to act as patient, personalized technical coaches.

**[View the Live Learning Plan Builder](https://sc137.github.io/Learning-Plan-Prompt-Builder/)**

---

## About the Project

Learning new digital tools can be challenging due to fast-changing interfaces and overly complex jargon. This tool acts as an structured guide, walking scholars through a series of choices to articulate their device setup, tech experience, project goals, learning cadences, and pedagogical preferences. 

The output is a detailed, copyable prompt that calibrates the AI tutor to teach in an intellectually respectful, growth-oriented, and Socratic manner.

### Target Audience
- **Graduate-Level Emeritus Scholars & Senior Professionals**: Academics and specialists who possess advanced analytical skills but may seek a structured, conceptual, and jargon-free starting point for new digital technologies.
- **Instructors & Support Staff**: Educational professionals coordinating technology training for senior learners who want to offer a self-paced, patient, and privacy-respecting helper tool.

---

## Key Features

- **Guided Step-by-Step Wizard**:
  - **Step 1: Choose Your Technology Focus**: Predefined topics (AI in research, archiving, publishing, collaboration, sheets) plus custom topics.
  - **Step 2: Experience & Device Context**: Configures settings for macOS, Windows, iPad, or Chromebook.
  - **Step 3: Define Goals & Time Commitment**: Helps set project-based learning goals and manageable weekly hour budgets.
  - **Step 4: Pedagogy & Coach Persona**: Choice of Socratic, academic peer, or patient coach dialogue styles.
  - **Step 5: Review & Export**: Direct prompt output with instant clipboard copy and local text file download options.
- **Customizable Output Format**: Directs the AI to format the final learning syllabus as a **Microsoft Word** compatible document, a structured **Excel/Sheets table**, a local interactive **HTML checklist**, or a standard chat dialogue.
- **Warm Paper Design Aesthetics**: Employs the calm, low-glare visual system defined by the course style guide (soft backgrounds, clear teal-blue accents, and defined typography pairings of Outfit and Inter).
- **WCAG 2.1 AA Compliance**: Built for high contrast (body text contrast ratio is 21:1), keyboard-only tab navigation, visible focus indicators, and screen-reader accessibility (using semantic fieldsets, landmarks, and live aria announcements).
- **Privacy & Safety**: Operates entirely client-side. Student responses are auto-saved to browser `localStorage` and never sent to external servers. All inputs can be cleared locally at any time.

---

## Local Development & Deployment

As a single-page HTML application, this project has no build pipeline, server requirements, or dependencies:

1. Clone or download the repository.
2. Open [index.html](file:///Users/sable/work-home/ecim502/resources/Learning-Plan-Builder/index.html) in any web browser to run it locally.
3. For deployment, simply host `index.html` on GitHub Pages, Canvas, or any static file hosting service.

---

## Authors & Attribution

Created for the **Emeritus Institute at Saddleback College** by [Professor Cantus](https://cantus.us/emeritus).
