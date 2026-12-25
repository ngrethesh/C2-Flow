# C2Flow AI 🚀

### Turn ideas into action. Organize work. Move forward.

C2Flow AI is a task and workflow management application designed to help individuals and teams organize their work, manage tasks, track progress, and transform goals into simple actionable plans through an intuitive workspace.

The project features a modern dashboard, task management interface, workflow tracking, and an AI Flow planning interface.

> **Project status:** Hackathon MVP / Demonstration

---

## ✨ Features

### 📊 Interactive Dashboard

- Overview of total, completed, and pending tasks.
- Workspace activity summary.
- Quick access to task management.
- Recent task overview.

### ✅ Task Management

- Create new tasks.
- Mark tasks as completed.
- Delete tasks.
- Assign priority levels.
- Track task status.

### 🤖 AI Flow

- Enter a goal or describe something you want to accomplish.
- Generate a basic task plan.
- Add generated tasks directly to the workspace.
- Turn larger goals into actionable steps.

**Note:** The current AI Flow implementation uses predefined local logic. A real AI model or API integration has not yet been connected.

### 🔄 Workflow Management

- Organize tasks using a Kanban-style interface.
- Track tasks across three stages:
  - To Do
  - In Progress
  - Done
- Update task statuses.

### 🎨 User Interface

- Modern dashboard layout.
- Dark mode and light mode.
- Responsive interface styling.
- Lucide icon integration.
- Dedicated workspace navigation.

### 🔐 Authentication Interface

- Sign-up and sign-in screens.
- Email and password input interface.
- Google and Apple sign-in interface placeholders.

**Note:** Real authentication and OAuth integrations are not implemented in the current MVP.

---

## 🛠️ Technology Stack

| Technology   | Purpose                              |
| ------------ | ------------------------------------ |
| React 19     | Frontend UI development              |
| Vite 8       | Development server and build tooling |
| JavaScript   | Application logic                    |
| CSS          | Interface styling                    |
| Lucide React | Icons                                |
| Oxlint       | Code linting                         |

---

## 📁 Project Structure

```text
C2-Flow/
│
├── C2Flow-ai/
│   ├── src/
│   │   ├── App.jsx
│   │   └── index.css
│   │
│   └── package.json
│
└── package-lock.json
```

---

## 🚀 Getting Started

Follow these instructions to run C2Flow AI locally.

### 1. Clone the repository

```bash
git clone https://github.com/ngrethesh/C2-Flow.git
```

### 2. Navigate to the application directory

```bash
cd C2-Flow/C2Flow-ai
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

### 5. Build for production

```bash
npm run build
```

### 6. Preview the production build

```bash
npm run preview
```

---

## ⚙️ Available Scripts

| Command           | Description                   |
| ----------------- | ----------------------------- |
| `npm run dev`     | Starts the development server |
| `npm run build`   | Builds the application        |
| `npm run lint`    | Runs Oxlint                   |
| `npm run preview` | Previews the production build |

---

## ⚠️ Current MVP Limitations

C2Flow AI is currently a frontend demonstration.

- Task data is maintained in application state and is not persisted across reloads.
- No backend database is connected.
- Authentication is simulated and does not verify real user accounts.
- Google and Apple authentication are placeholders.
- AI Flow does not currently use an external AI service.
- Production authentication, persistent storage, and third-party integrations require further development.

Do not use the current demonstration for confidential or sensitive information.

---

## 🔮 Future Development

Potential areas for future development include:

- Real AI-powered workflow generation.
- Backend API integration.
- Secure authentication and authorization.
- Persistent task and user data storage.
- Team collaboration and workspace management.
- Advanced workflow automation.
- Notifications and task reminders.
- Productivity analytics.

---

## 👨‍💻 Developer

**Rethesh Narayanagiri**

B.Tech Computer Science & Engineering (AI & ML)
Founder – CodeInCave

- GitHub: [https://github.com/ngrethesh](https://github.com/ngrethesh)
- LinkedIn: [https://www.linkedin.com/in/rethesh-narayanagiri/](https://www.linkedin.com/in/rethesh-narayanagiri/)

---

## 📄 License

No open-source license has currently been specified for this repository. All rights are reserved unless a license is added.

---

\<p align="center">   \*\*C2Flow AI\*\*   \<br />   Built for teams that move forward. 🚀 \</p>
