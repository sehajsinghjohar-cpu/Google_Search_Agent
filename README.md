# 🛰️ Gemini Live Search Agent

A real-time AI search assistant built with **Streamlit** and the **Google Gemini API**. Unlike traditional chatbots that rely only on pretrained knowledge, this application uses **Google Search Grounding** to retrieve up-to-date information directly from the web, ensuring responses are accurate, current, and verifiable.

---

## 🚀 Features

- 🌐 **Real-Time Google Search**
  - Retrieves the latest information directly from Google Search using Gemini's Search Grounding.

- 🤖 **Powered by Gemini 2.5 Flash**
  - Uses Google's fast and efficient Gemini 2.5 Flash model for intelligent responses.

- 🔑 **Bring Your Own API Key**
  - Users securely provide their own Gemini API key during runtime.

- 💬 **Conversational Chat Interface**
  - Interactive chatbot experience with persistent conversation history.

- 🧠 **Context-Aware Responses**
  - Maintains previous conversation context, allowing natural follow-up questions.

- 🔗 **Source Citations**
  - Every grounded response includes clickable source links for verification.

- ⚡ **Fast Search Experience**
  - Combines Google's search infrastructure with Gemini's reasoning capabilities.

- 🎨 **Simple & Minimal UI**
  - Built using Streamlit for an intuitive and clean user experience.

---

## 🛠️ Tech Stack

- Python
- Streamlit
- Google Gemini API
- Gemini 2.5 Flash
- Google Search Grounding

---

## 📂 Project Structure

```text
Google_Search_Agent/
├── GoogleSearchAgent.py
├── requirements.txt
└── README.md
```

---

## ▶️ Running the Application

Launch the Streamlit app using:

```bash
streamlit run GoogleSearchAgent.py
```

---

## 💡 How It Works

1. Enter your Gemini API key.
2. Ask any question about current events, technology, sports, finance, science, or general knowledge.
3. The application sends your query to Gemini with **Google Search Grounding** enabled.
4. Google Search retrieves relevant live information.
5. Gemini synthesizes the search results into a concise and informative response.
6. Source links are displayed for transparency and verification.

---

## 🔄 Workflow

```text
User Query
      │
      ▼
Gemini API
      │
      ▼
Google Search Grounding
      │
      ▼
Latest Web Information
      │
      ▼
Gemini 2.5 Flash
      │
      ▼
Grounded AI Response
      │
      ▼
Verified Sources
```

---

## 💬 Example Queries

- What are today's top technology news stories?
- Summarize the latest AI developments.
- Who won the most recent Formula 1 race?
- What is the current price of Bitcoin?
- Explain today's stock market performance.
- What are the latest announcements from Google I/O?
- Give me recent updates on NASA's Artemis program.

---

## ✨ Key Highlights

- Live web search powered by Google.
- Every response is grounded in real-time search results.
- Clickable references improve transparency and fact-checking.
- Conversation history enables context-aware follow-up questions.
- Lightweight Streamlit interface with minimal setup.

---

## 🔒 Security

Users provide their own Gemini API key during runtime. The application uses the key only for the active session and does **not** store or share API credentials.

---

## 🌟 Future Enhancements

- Streaming responses
- Support for image and video search
- Export chat history
- Voice input
- Multi-language support
- Search filters by date or domain
- Dark mode and UI enhancements
- Conversation summarization

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

Built with ❤️ using **Python**, **Streamlit**, and **Google Gemini**.
