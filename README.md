## License

This project is licensed under the [MIT License](LICENSE).

# 🤖 AI Roadmap Generator

## Project contribution

Turns a learner's goals into a structured AI-learning plan, making an otherwise open-ended path into practical next steps.

## Architecture

```mermaid
flowchart LR
  U[Learner goals] --> UI[Roadmap generator]
  UI --> P[Prompt and planning logic]
  P --> L[LLM]
  L --> R[Structured AI learning roadmap]
```

The **AI Roadmap Generator** is an interactive Jupyter Notebook that helps users automatically create personalized AI learning roadmaps based on their goals, skill levels, and interests.  
It leverages intelligent content generation and structured planning to outline the path to mastering Artificial Intelligence.

---

## 🚀 Features

- 🧩 **Interactive Inputs:** Define your current level, interests, and target AI domain.
- 🧠 **Automated Roadmap Generation:** Generates structured learning paths with topics, tools, and timelines.
- 📊 **Visual Roadmaps:** Optionally visualize the roadmap as a timeline or flowchart.
- 💡 **Adaptive Suggestions:** Recommends resources (courses, frameworks, projects) suited to your profile.
- 🗂️ **Exportable Outputs:** Save your roadmap as `.txt`, `.csv`, or `.pdf`.

---

## 🧰 Tech Stack

| Category | Tools / Libraries Used |
|-----------|------------------------|
| Language | Python 3 |
| Environment | Jupyter Notebook |
| Core Libraries | `pandas`, `numpy`, `os`, `gradio`, `dotenv`, `uuid`, `google.generativeai` |
| Visualization | `matplotlib`, `PIL`, `cv2` |
| Automation | `threading`, `smtplib`, `logging` |

---

## ⚙️ Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/AryaLolusare2712/ai-roadmap-generator.git
   cd ai-roadmap-generator
   ```
2. Launch the notebook:
    ```bash
    jupyter notebook "AI Roadmap Generator.ipynb"
    ```

3. (Optional) Set up your environment variables:

- Create a .env file

- Add your API keys (e.g., Google Generative AI API key)

---

## 📘 Usage

1. Open the notebook.

2. Enter your current skill level, target field (e.g., ML, NLP, CV).

3. Run the roadmap generation cells.

4. Get your personalized AI learning roadmap instantly!
