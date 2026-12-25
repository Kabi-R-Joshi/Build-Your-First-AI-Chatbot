# 🤖 Build Your First AI Chatbot

### Your First Step Towards Building AI-Powered Applications

A Python-based AI chatbot featuring an interactive Streamlit interface, conversational messaging, and custom CSS styling. This project explores the fundamentals of building chatbot applications using Python and LangChain.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Streamlit](https://img.shields.io/badge/Framework-Streamlit-red)
![LangChain](https://img.shields.io/badge/AI%20Framework-LangChain-green)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

---

## 📌 About the Project

**Build Your First AI Chatbot** is a beginner-friendly project focused on understanding how conversational AI applications are developed.

The project combines Python, LangChain components, and Streamlit to create an interactive chatbot interface where users can communicate with an AI assistant.

The primary objective is to understand the fundamentals of chatbot development, manage conversational messages, integrate AI models, and build a clean user interface.

This project is part of my journey into Generative AI and Large Language Model (LLM) application development.

## ✨ Features

- **Interactive Chat Interface:** Communicate with the AI assistant through a user-friendly interface.
- **Streamlit UI:** A clean and responsive web-based application.
- **Conversational Messaging:** Displays user and AI messages in a chat format.
- **New Chat:** Start a fresh conversation.
- **Clear Conversation:** Clear the existing conversation.
- **Custom Styling:** Improved interface using CSS.
- **Environment Configuration:** Uses environment variables to manage API credentials.

## 🖥️ Application Preview

Here is a preview of the chatbot application:

![AI Chatbot Demo](assets/chatbot-demo.png)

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
│
├── chatbot.py             # Chatbot implementation and logic
│
├── style.css              # Custom CSS styling
│
├── assets/
│   └── chatbot-demo.png   # Application screenshot
│
├── .env                   # API credentials (not committed)
│
└── README.md              # Project documentation
```

## ⚙️ Getting Started

Follow these instructions to run the project on your local machine.

### Prerequisites

Make sure you have the following installed:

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

Activate the environment on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install Dependencies

```bash
pip install streamlit langchain langchain-core python-dotenv
```

Install any additional model-provider packages required by your implementation.

### 5. Configure Environment Variables

Create a `.env` file in the project root and add the API credentials required by your chatbot.

Example:

```env
GROQ_API_KEY=your_api_key_here
```

Use the environment variable names expected by your Python code.

**Important:** Never commit or share your `.env` file or API keys publicly.

### 6. Run the Application

Start the Streamlit application:

```bash
streamlit run Chatbot_streamlit.py
```

Open the local URL displayed in your terminal, usually:

```text
http://localhost:8501
```

You can now interact with your AI chatbot!

## 🧠 Key Learning Outcomes

Through this project, I explored:

- Building interactive applications using Streamlit.
- Understanding conversational AI application structure.
- Working with LangChain message components.
- Managing user and AI messages.
- Separating application logic from the user interface.
- Using environment variables for API configuration.
- Customizing application interfaces with CSS.

## 🚀 Future Improvements

The project can be extended with the following features:

- [ ] Persistent conversation history.
- [ ] Streaming AI responses.
- [ ] Multiple LLM model support.
- [ ] Conversation memory.
- [ ] Chat export functionality.
- [ ] Improved error handling.
- [ ] Markdown and code formatting in responses.
- [ ] Deployment to Streamlit Community Cloud.

## 🔄 Maintenance & Updates

This repository is maintained as a practical learning project.

- Code improvements and bug fixes will be added as needed.
- New features will be introduced progressively.
- Dependencies may be updated as the underlying frameworks evolve.
- Documentation will be updated alongside significant changes.

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

If you would like to contribute:

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Commit your changes.
5. Submit a Pull Request.

## 👨‍💻 Author

**Kabi Raj Joshi**

B.Tech – Computer Science and Engineering

Interested in Artificial Intelligence, Machine Learning, Generative AI, and Software Development.

---

If you find this project useful, consider giving it a ⭐!

**Keep Learning. Keep Building. Keep Innovating. 🚀**
