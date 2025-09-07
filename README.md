📧 Email Writer Assistant

AI-powered email reply generator that helps you draft professional, casual, or friendly replies instantly.
Built with Spring Boot (Backend), React (Frontend), and a Chrome Extension that integrates directly into Gmail.
---
🚀 Features

✨ Generate AI-powered email replies using Google Gemini API
🎨 Choose tone: Professional, Casual, or Friendly
💻 Frontend app with React + Material UI
⚡ Backend API built with Spring Boot & WebClient
📎 Chrome Extension to add AI Reply button in Gmail
📋 Copy generated reply with one click
---
🏗️ Project Structure
email-writer/
│
├── backend/               # Spring Boot backend (Java)
│   ├── com.email.writer.app
│   │   ├── EmailRequest.java
│   │   ├── EmailGeneratorService.java
│   │   └── EmailGeneratorController.java
│   └── EmailWriterBkApplication.java
│
├── frontend/              # React frontend (Vite + MUI)
│   ├── src/
│   │   ├── App.jsx
│   │   └── index.jsx
│
├── extension/             # Chrome Extension
│   ├── content.js
│   ├── manifest.json
│   └── content.css
│
└── README.md
---
⚙️ Backend Setup (Spring Boot)

Clone the repository:

git clone https://github.com/yourusername/email-writer.git
cd email-writer/backend
---

Configure your application.properties:

gemini.api.url=https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=
gemini.api.key=YOUR_GEMINI_API_KEY
server.port=8080
---

Run the backend:

./mvnw spring-boot:run
---

API endpoint:

POST http://localhost:8080/api/email/generate
Body:
{
  "emailContent": "Hi, can we meet tomorrow?",
  "tone": "professional"
}
---
🎨 Frontend Setup (React + Vite)

Navigate to frontend:

cd ../frontend

---
Install dependencies:

npm install
---

Run frontend:

npm run dev

---
Open http://localhost:5173

📎 Chrome Extension Setup
Go to chrome://extensions/
Enable Developer Mode
Click Load unpacked and select the extension/ folder
Open Gmail → Compose → See AI Reply button in toolbar
---
🖥️ Usage

Paste an email into the frontend OR open Gmail compose window.
Choose tone (optional).
Click Generate Reply or the Gmail AI Reply button.
Copy or edit reply before sending.
---
📌 Tech Stack

Backend: Spring Boot, WebClient, Jackson, Lombok
Frontend: React, Vite, Material UI, Axios
Extension: Vanilla JS, Chrome Manifest v3
---
AI API: Google Gemini

🔮 Future Enhancements
 Support multiple languages
 Add subject line suggestions
 Save reply history in database
 Deploy backend & frontend to cloud
---
🤝 Contributing

Pull requests are welcome!
For major changes, open an issue first to discuss what you’d like to change.
---
🙋‍♂️ Author

Bharani Kumar  
[GitHub](https://github.com/J0shethan)

---

 📄 License

This project is open-source and free to use.
