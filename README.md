🔮 The Magician AI Reader

An AI-powered tarot reading application that blends symbolic interpretation with modern language models to generate meaningful, context-aware insights from natural language queries.

🚀 Overview

The Magician AI Reader is an intelligent system that simulates tarot card readings using a local AI model. It interprets user queries and generates personalized insights based on structured tarot knowledge.

This project demonstrates how AI + symbolic datasets can be combined to build creative, interpretable applications.

✨ Features

🧠 AI-Powered Interpretations
Uses a local language model to generate human-like tarot readings.

💬 Natural Language Interaction
Accepts free-form text input for intuitive user experience.

🔐 Privacy-Focused (Local Model)
Runs entirely on a local model (phi4) via Ollama.

📊 Structured Knowledge Base
Tarot meanings stored in CSV format for easy customization and scalability.

🎴 Flexible Card Spreads
Supports 3-card, 5-card, and 7-card readings.

📈 Insight Generation
Converts symbolic tarot data into meaningful, contextual responses.

🛠️ Tech Stack

Python

Streamlit (Frontend UI)

Ollama (Local LLM runtime)

phi4 Model

CSV-based Data System

⚙️ Installation
Prerequisites

Python 3.8+

pip

Ollama installed and running

# Install Ollama model
ollama pull phi4
ollama serve
Setup
# Clone repository
git clone https://github.com/your-username/TheMagician-IA-Reader.git
cd TheMagician-IA-Reader

# Create virtual environment
python -m venv venv

# Activate environment
# Windows:
venv\Scripts\activate

# macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
▶️ Run the Application
streamlit run app.py

App will be available at:

http://localhost:8501
📖 Usage

Open the app in your browser

Enter your question or input text

Select number of tarot cards (3 / 5 / 7)

View AI-generated interpretations and insights

🧠 How It Works

User input is processed using a local LLM (phi4)

Tarot meanings are fetched from a CSV knowledge base

The AI combines:

Context from user query

Symbolic tarot meanings

Generates a coherent, interpretative response

🎯 Use Cases

🔬 AI experimentation with symbolic data

📚 NLP + knowledge-grounded generation

🎨 Creative AI applications

🧪 Local LLM testing and deployment

📂 Project Structure
├── app.py                 # Streamlit frontend
├── requirements.txt      # Dependencies
├── data/
│   └── tarots.csv        # Tarot meanings dataset
├── README.md
🤝 Contributing

Contributions are welcome!

# Steps:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Submit a pull request

For major changes, open an issue first.

📌 Highlights

Combines AI + structured symbolic knowledge

Fully local and privacy-friendly

Demonstrates real-world LLM integration

Clean, extensible architecture

📜 License

This project is open-source and available under the MIT License.