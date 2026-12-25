# 🤖 Build Your First AI Chatbot

### Your First Step Towards Building AI-Powered Applications

A Python-based AI chatbot featuring an interactive Streamlit interface, conversational messaging, and custom CSS styling.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Streamlit](https://img.shields.io/badge/Framework-Streamlit-red)
![LangChain](https://img.shields.io/badge/AI%20Framework-LangChain-green)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

---

## 📌 About the Project

Welcome to **Build Your First AI Chatbot**!

This project demonstrates how to develop an interactive AI chatbot using Python, LangChain components, and Streamlit.

The goal is to understand the fundamentals of conversational AI application development, work with AI model integrations, manage chat messages, and build a user-friendly interface.

This project is part of my journey into Generative AI and Large Language Model (LLM) application development.

## ✨ Features

- **Interactive Chat Interface:** Communicate with the AI assistant through a user-friendly interface.
- **Streamlit UI:** A clean web-based application.
- **Conversational Messaging:** Displays user and AI messages in a chat format.
- **New Chat:** Start a fresh conversation.
- **Clear Conversation:** Clear existing conversation messages.
- **Custom Styling:** Improved interface using CSS.
- **Environment Configuration:** Manage API credentials using environment variables.

## 🖥️ Application Preview

Here is a preview of the chatbot application:

![AI Chatbot Demo](chatbot-demo.png)

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive web interface |
| LangChain | LLM application development |
| LangChain Core | Message and conversational components |
| CSS | Custom UI styling |
| Python Dotenv | Environment variable management |

## 📂 Project Structure

```text
Build-Your-First-AI-Chatbot/
│
├── Chatbot_streamlit.py   # Streamlit application interface
├── chatbot.py             # Chatbot implementation and logic
├── style.css              # Custom CSS styling
├── chatbot-demo.png       # Application screenshot
└── README.md              # Project documentation
```

## ⚙️ Getting Started

Follow these instructions to run the project locally.

### Prerequisites

- Python 3.10 or above
- Git
- VS Code or any Python IDE

### 1. Clone the Repository

```bash
git clone https://github.com/Kabi-R-Joshi/Build-Your-First-AI-Chatbot.git
```

### 2. Navigate to the Project Directory

```bash
cd Build-Your-First-AI-Chatbot
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install Dependencies

```bash
pip install streamlit langchain langchain-core python-dotenv
```

Install any additional model-provider packages required by the implementation.

### 5. Configure Environment Variables

Create a `.env` file in the project root.

Add the API credentials required by your chatbot:

```env
GROQ_API_KEY=your_api_key_here
```

Use the exact environment variable names expected by your Python code.

**Important:** Never upload your `.env` file or expose API keys publicly.

### 6. Run the Application

```bash
streamlit run Chatbot_streamlit.py
```

Open the local URL displayed in your terminal, usually:

```text
http://localhost:8501
```

You can now interact with your AI chatbot!

## 🧠 Learning Outcomes

Through this project, I explored:

- Building interactive applications using Streamlit.
- Understanding conversational AI application structure.
- Working with LangChain message components.
- Managing user and AI messages.
- Separating application logic from the user interface.
- Using environment variables for API configuration.
- Customizing application interfaces with CSS.

## 🚀 Future Improvements

- [ ] Persistent conversation history.
- [ ] Streaming AI responses.
- [ ] Multiple LLM model support.
- [ ] Conversational memory.
- [ ] Chat export functionality.
- [ ] Improved error handling.
- [ ] Markdown and code formatting in responses.
- [ ] Deployment to Streamlit Community Cloud.

## 🔄 Maintenance & Updates

This repository is maintained as part of my continuous learning journey in Generative AI.

- New features and improvements will be added progressively.
- Existing code will be updated as needed.
- Dependencies will be reviewed as frameworks evolve.
- Bugs and implementation issues will be fixed as they are identified.
- Documentation will be updated alongside significant changes.

## 🤝 Contributing

Suggestions, improvements, and contributions are welcome!

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Commit your changes.
5. Submit a Pull Request.

## 📚 Resources

- [LangChain Documentation](https://python.langchain.com/docs/introduction/)
- [Streamlit Documentation](https://docs.streamlit.io/)
- [Python Documentation](https://docs.python.org/3/)
- [Hugging Face](https://huggingface.co/docs)

## 👨‍💻 Author

**Kabi Raj Joshi**

If you find this project useful, consider giving it a ⭐!

**Keep Learning. Keep Building. Keep Innovating. 🚀**
