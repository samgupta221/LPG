# LPG – LinkedIn Post Generator

An AI-powered LinkedIn Post Generator built using **Python, Streamlit, LangChain, and Groq LLM**. The application generates personalized LinkedIn posts based on selected topics, preferred content length, and language.

It uses **Few-Shot Learning** to generate posts inspired by existing LinkedIn writing examples, helping maintain a consistent writing style.

## ✨ Features

- **AI-Powered Content Generation:** Generate professional LinkedIn posts using Groq LLM.
- **Topic Selection:** Choose from available topics and categories.
- **Customizable Length:** Generate Short, Medium, or Long posts.
- **Multi-Language Support:** Generate content in English and Hinglish.
- **Few-Shot Learning:** Uses existing LinkedIn posts as examples to guide the writing style.
- **Data Preprocessing:** Extracts metadata, identifies languages, counts lines, and categorizes tags.
- **Tag Standardization:** Combines similar tags into unified categories.
- **Interactive UI:** Simple and user-friendly Streamlit interface.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive web interface |
| LangChain | LLM integration and prompt management |
| Groq API | AI-powered text generation |
| Llama 3.1 | Large Language Model |
| Pandas | Data processing and filtering |
| JSON | Data storage and structured output |
| Python-dotenv | Environment variable management |

## 📂 Project Structure

```text
LPG/
│
├── data/
│   ├── raw_posts.json
│   └── processed_posts.json
│
├── main.py
├── few_shot.py
├── llm_helper.py
├── post_generator.py
├── preprocess.py
│
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

### 📌 File Descriptions

- **main.py:** Entry point of the application. Handles user inputs and displays generated LinkedIn posts.
- **few_shot.py:** Loads existing posts, categorizes their lengths, and filters examples based on topic and language.
- **llm_helper.py:** Configures the Groq LLM using LangChain and environment variables.
- **post_generator.py:** Creates prompts and generates LinkedIn posts using few-shot examples.
- **preprocess.py:** Extracts post metadata, identifies languages, and standardizes tags.
- **data/:** Stores raw and processed LinkedIn post datasets.
- **requirements.txt:** Contains the required Python dependencies.

## ⚙️ How It Works

The application follows an AI-powered content generation workflow:

```text
       Existing LinkedIn Posts
                |
                ▼
        Data Preprocessing
                |
                ▼
       Metadata Extraction
                |
                ▼
          Tag Unification
                |
                ▼
       Processed Posts Data
                |
                ▼
       User Selects Options
                |
         ┌──────┼──────┐
         ▼      ▼      ▼
       Topic  Length Language
         └──────┼──────┘
                |
                ▼
       Few-Shot Example Selection
                |
                ▼
        Prompt Generation
                |
                ▼
          Groq LLM
                |
                ▼
       Generated LinkedIn Post
```

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/samgupta221/LPG.git
```

### 2. Navigate to the Project Directory

```bash
cd LPG
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

** macOS / Linux:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the root directory.

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL_NAME=llama-3.1-8b-instant
```

Get your API key from [Groq Console](https://console.groq.com/).

**Important:** Never upload your `.env` file or expose your API key publicly.

### 6. Prepare the Dataset

Place your LinkedIn post datasets inside the `data/` directory:

- `raw_posts.json` – Original LinkedIn posts.
- `processed_posts.json` – Posts enriched with metadata such as language, line count, and tags.

Run preprocessing when you need to generate the processed dataset:

```bash
python -c "from preprocess import process_posts; process_posts('data/raw_posts.json', 'data/processed_posts.json')"
```

### 7. Run the Application

```bash
python -m streamlit run main.py
```

The application will open in your browser at:

```text
http://localhost:8501
```

## 🎯 How to Use

1. Launch the application.
2. Select a topic from the available categories.
3. Choose your preferred post length:
   - Short (1–5 lines)
   - Medium (6–10 lines)
   - Long (11–15 lines)
4. Select your preferred language:
   - English
   - Hinglish
5. Click the **Generate** button.
6. View your AI-generated LinkedIn post.

