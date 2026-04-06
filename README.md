# 🚀 GenAI with Groq & LangChain

This project demonstrates how to integrate **Groq LLM** with **LangChain** in Python to build a simple Generative AI application.

It uses the `llama-3.3-70b-versatile` model to generate responses efficiently.

---

## 📌 Features

- ✅ Easy integration with Groq API  
- ✅ Uses LangChain for structured LLM interaction  
- ✅ Fast and efficient AI responses  
- ✅ Beginner-friendly implementation  

---

## 🛠️ Tech Stack

- Python 🐍  
- LangChain  
- Groq API  

---

## 📂 Project Structure

```

├── notebook.ipynb
├── README.md
└── requirements.txt

````

---

## ⚙️ Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
````

2. Install dependencies:

```bash
pip install langchain_groq
```

---

## 🔑 Setup API Key

Set your Groq API key as an environment variable:

```python
import os
os.environ["Groq_API_Key"] = "your_api_key"
```

---

## ▶️ Usage

Run the following code:

```python
from langchain_groq import ChatGroq
import os

os.environ["Groq_API_Key"] = "your_api_key"

groq_chat = ChatGroq(
    model="llama-3.3-70b-versatile",
    temperature=0
)

response = groq_chat.invoke("Explain Gen ai.")
print(response.content)
```

---

## 📊 Example Output

```
Generative AI refers to...
```

---

## 📈 Future Improvements

* Add Streamlit UI
* Build chatbot interface
* Add memory to conversation
* Deploy as web app

---

## 🤝 Contributing

Feel free to fork this repo and submit pull requests.

---

## 📜 License

This project is open-source and available under the MIT License.

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!

```

