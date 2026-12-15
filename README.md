# 🧬 MedBot 3D — AI-Powered Medical Anatomy Chatbot

An AI-powered medical learning assistant that explains human anatomy and medical concepts in simple language or detailed clinical depth, with interactive **3D human anatomy models directly inside the chat interface**.

MedBot 3D combines conversational AI with 3D anatomy visualisation to make learning about the human body more interactive, accessible and engaging.

> ⚠️ **Disclaimer:** MedBot 3D is designed strictly for educational purposes. It is not a substitute for professional medical advice, diagnosis, or treatment.

---

## 📌 Overview

Understanding human anatomy and medical concepts can be challenging, especially for students who are new to the subject.

MedBot 3D aims to make medical learning easier through an AI-powered chatbot that provides explanations based on the user's preferred level of understanding.

Users can ask questions about organs, body systems, diseases, and medical concepts. They can also request interactive 3D anatomy models to explore different structures of the human body.

The chatbot maintains conversational context, allowing users to ask follow-up questions without repeating previous information.

---

## ✨ Key Features

### 💬 1. AI-Powered Medical Chatbot
- Answers questions related to human anatomy and medical concepts.
- Provides clear and understandable explanations.
- Maintains conversation history for contextual responses.
- Supports natural follow-up questions.

### 🎚️ 2. Adjustable Explanation Depth
Users can choose how detailed they want their answers to be.

- **Simple Mode:** Easy explanations, basic definitions, and relatable examples.
- **Detailed Mode:** In-depth explanations covering anatomical structures, physiology, blood supply, nerve supply, and relevant clinical conditions.

### 🫀 3. Interactive 3D Anatomy Models
- Displays interactive 3D human anatomy models.
- Supports anatomy visualisation through BioDigital Human and Sketchfab embeds.
- Allows users to explore anatomical structures visually.
- Opens relevant 3D models based on user requests.

Example prompt:

"Show me a 3D model of the human heart."

### 🔁 4. Context-Aware Conversations
- Remembers previous messages within the conversation.
- Understands follow-up questions.
- Builds on earlier explanations.
- Supports prompts such as "Tell me more", "Why does this happen?" and "Explain in detail".

### 📝 5. Markdown-Based Responses
- Organised headings and subheadings.
- Bold text and bullet points.
- Numbered explanations.
- Tables for comparing medical concepts.
- Easy-to-read response formatting.

### ⚡ 6. Fast AI Responses
- Uses the Groq API for AI inference.
- Provides fast responses to medical and anatomy-related questions.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| HTTP Client | Axios |
| Markdown Rendering | React Markdown |
| Icons | Lucide React |
| Backend | Node.js |
| Backend Framework | Express.js |
| AI Integration | Groq API |
| AI SDK | groq-sdk |
| 3D Visualisation | BioDigital Human |
| 3D Model Embeds | Sketchfab |

---

## 🏗️ System Architecture

MedBot 3D follows a client-server architecture in which the React frontend communicates with the Node.js backend through REST API endpoints.

### Architecture Workflow

1. The user enters a medical or anatomy-related question in the chatbot.
2. The React frontend sends the message and conversation history to the backend.
3. The Express server receives the request through the chat API.
4. The backend communicates with the Groq API to generate an appropriate response.
5. The AI-generated response is returned to the frontend.
6. The frontend displays the response using Markdown formatting.
7. If the user requests a 3D anatomy model, the application retrieves the relevant model information and opens the embedded 3D viewer.

### Architecture Diagram

```text
             USER
               |
               v
       REACT FRONTEND
          (Vite)
               |
               v
        AXIOS REQUEST
               |
               v
       NODE.JS BACKEND
          (Express)
               |
          +----+----+
          |         |
          v         v
       GROQ API   MODELS API
          |         |
          v         v
      AI RESPONSE  3D MODEL
          |        REGISTRY
          |         |
          +----+----+
               |
               v
       REACT FRONTEND
               |
        +------+------+
        |             |
        v             v
    CHAT DISPLAY   3D VIEWER
```

---

## 📁 Project Structure

```text
MedBot3D/
│
├── backend/
│   ├── server.js
│   │
│   ├── routes/
│   │   ├── chat.js
│   │   └── models.js
│   │
│   ├── .env.example
│   └── package.json
│
├── frontend/
│   ├── index.html
│   ├── src/
│   │   ├── components/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   │
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── package.json
│
├── start.sh
├── start.bat
├── SETUP_AND_RUN.bat
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

Follow these instructions to run MedBot 3D on your local machine.

### Prerequisites

Before starting, make sure you have installed:

- [Node.js](https://nodejs.org/) — Version 18 or higher.
- npm — Node Package Manager.
- A modern web browser.
- Internet connection for AI API access and 3D model embeds.
- A free Groq API key.

### Step 1: Clone the Repository

Open your terminal and run:

```bash
git clone https://github.com/<your-username>/MedBot3D.git
```

Navigate to the project directory:

```bash
cd MedBot3D
```

### Step 2: Configure the Backend

Navigate to the backend directory:

```bash
cd backend
```

Install the dependencies:

```bash
npm install
```

Create a `.env` file using the example configuration:

**Windows:**

```bash
copy .env.example .env
```

**Mac/Linux:**

```bash
cp .env.example .env
```

### Step 3: Configure the Groq API Key

1. Visit [Groq Console](https://console.groq.com/keys).
2. Sign in or create an account.
3. Generate an API key.
4. Open the `backend/.env` file.
5. Add your API key.

```env
GROQ_API_KEY=your_groq_api_key_here
PORT=5000
```

> 🔒 **Security Note:** Never upload your `.env` file or expose your API key publicly. Keep it inside the backend directory and ensure it is included in `.gitignore`.

### Step 4: Start the Backend Server

From the backend directory, execute:

```bash
npm run dev
```

The backend server should start on:

```text
http://localhost:5000
```

### Step 5: Start the Frontend

Open another terminal window and navigate to the frontend directory:

```bash
cd frontend
```

Install the frontend dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The frontend will be available at:

```text
http://localhost:5173
```

Open the URL in your browser to start using MedBot 3D.

---

## 💻 Running the Application

You need two terminals running simultaneously during development.

| Terminal | Component | Command |
|---|---|---|
| Terminal 1 | Backend | `npm run dev` |
| Terminal 2 | Frontend | `npm run dev` |

### Quick Start (Windows)

You can also use the provided batch files:

- `SETUP_AND_RUN.bat` — First-time setup.
- `start.bat` — Start both servers.

### Quick Start (Mac/Linux)

Run:

```bash
chmod +x start.sh
./start.sh
```

---

## 💬 Example Prompts

Try these prompts to explore the features of MedBot 3D.

| User Prompt | Expected Functionality |
|---|---|
| Explain the nervous system in simple language. | Provides an easy-to-understand explanation. |
| Explain the human heart in detail. | Gives a detailed anatomical explanation. |
| Show me a 3D model of the heart. | Opens an interactive 3D heart model. |
| What is the function of the liver? | Explains the structure and function of the liver. |
| What causes kidney stones? | Explains the general causes and mechanisms. |
| Explain the structure of the brain. | Provides an anatomy-focused explanation. |
| Tell me more about it. | Continues the previous conversation. |
| Explain this in simpler words. | Simplifies the previous response. |

---

## 🔌 API Documentation

MedBot 3D uses REST API endpoints to connect the frontend and backend.

### 1. Chat API

**Endpoint:**

```http
POST /api/chat
```

**Description:**

Accepts a user message and conversation history and returns an AI-generated response.

**Request Body:**

```json
{
  "message": "Explain the human heart",
  "history": []
}
```

**Response:**

```json
{
  "reply": "The human heart is a muscular organ...",
  "model": "Groq AI model"
}
```

### 2. Anatomy Models API

**Endpoint:**

```http
GET /api/models
```

**Description:**

Returns the available 3D anatomy models registered in the application.

### 3. Health Check API

**Endpoint:**

```http
GET /health
```

**Description:**

Checks whether the backend server is running and whether the API key is configured.

---

## 🧠 How MedBot 3D Works

The application combines conversational AI and 3D model integration.

**AI Conversation Processing**

- Receives user questions through the chat interface.
- Sends the message and conversation history to the backend.
- Uses the Groq API to generate contextual responses.
- Returns the generated answer to the frontend.

**3D Anatomy Visualisation**

- Maintains a registry of available anatomy models.
- Identifies relevant anatomy models based on user requests.
- Loads supported BioDigital Human or Sketchfab embeds.
- Displays the selected model within the application.

**Conversation Context**

- Stores conversation messages during the active chat.
- Sends previous messages along with new questions.
- Allows the AI to understand follow-up questions.

---

## 🧯 Troubleshooting

| Problem | Possible Solution |
|---|---|
| `ECONNRESET` error | Check whether the backend server is running. |
| Groq API key not set | Verify the `backend/.env` file and API key. |
| Blank frontend page | Restart the frontend and check the browser console. |
| Backend connection failed | Verify the backend port and frontend API configuration. |
| 3D model not loading | Check your internet connection and embed permissions. |
| npm install errors | Check your Node.js version and reinstall dependencies. |
| AI response not generated | Check the Groq API key, model availability, and API limits. |

---

## 🔮 Future Enhancements

The project can be extended with additional features to improve the learning experience.

- 👤 **User Authentication:** Add registration and login functionality.
- 💾 **Saved Chat History:** Allow users to save and revisit previous conversations.
- 🌍 **Multi-language Support:** Provide medical explanations in different languages.
- 🎤 **Voice Interaction:** Add speech-to-text and text-to-speech functionality.
- 🧠 **AI-Powered Quizzes:** Generate anatomy quizzes and practice questions.
- 📚 **Medical Learning Resources:** Integrate educational references and learning materials.
- 🫀 **Expanded 3D Library:** Include additional organs, muscles, bones, and body systems.
- 📱 **Responsive Design:** Improve usability across desktop, tablet, and mobile devices.

---

## 🎯 Project Objectives

- Make learning human anatomy easier and more interactive.
- Provide medical explanations at different levels of complexity.
- Combine conversational AI with 3D anatomy visualisation.
- Help students explore human body structures through interactive models.
- Create an accessible educational platform for anatomy learning.

---

## 🎓 Target Users

MedBot 3D is intended for:

- Medical students.
- Anatomy and biology students.
- Healthcare learners.
- Students interested in understanding human anatomy.
- Anyone interested in learning basic medical concepts.

---

## 🔐 Safety and Disclaimer

MedBot 3D is an educational application and should only be used for learning and general medical knowledge.

- AI-generated responses may contain inaccuracies.
- Medical information should be verified using reliable educational and clinical sources.
- The application does not provide professional medical diagnosis or treatment.
- Users should consult qualified healthcare professionals for personal medical concerns.

---

## 📄 License

This project is currently intended for educational and learning purposes.

If you plan to distribute or publish it publicly, consider adding an appropriate open-source license, such as the [MIT License](https://opensource.org/license/mit).

Also ensure that third-party 3D model assets and embedded content are used according to their respective licensing and usage terms.

---

## 🙏 Acknowledgements

Special thanks to the following technologies and platforms that make this project possible:

- [Groq](https://groq.com/) — Fast AI inference.
- [React](https://react.dev/) — Frontend development.
- [Vite](https://vite.dev/) — Frontend build tooling.
- [Tailwind CSS](https://tailwindcss.com/) — UI styling.
- [Node.js](https://nodejs.org/) — Backend runtime.
- [Express.js](https://expressjs.com/) — Backend framework.
- [BioDigital Human](https://www.biodigital.com/) — Interactive human anatomy visualisation.
- [Sketchfab](https://sketchfab.com/) — 3D model embeds.

---

## 👩‍💻 Developed With

**MedBot 3D — Making Medical Learning Interactive Through AI and 3D Visualisation.**

If you find this project useful, consider giving the repository a ⭐ on GitHub!

