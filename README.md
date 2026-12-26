# TaskAble

A classroom app that helps autistic students get through daily activities. A teacher assigns a task, the Gemini API breaks it into small steps, and the student sees one clear list to work through.

Built by a team at HOTH, UCLA's Hack on the Hill hackathon, in 2026.

**[Live demo](https://taskable-bice.vercel.app/)** (teacher password: `teacher`) · [Write-up](https://victorgusev.com/projects/taskable)

## Features

**Teacher dashboard**
- Create, assign and remove tasks
- Start and pause class sessions
- Manage the roster and follow each student's progress, emotions and rewards live

**Student view**
- A distraction-free list of active tasks
- Tasks split into short, kid-friendly steps
- Stars for finished tasks, spent on trees in a "Reward Forest"
- A way to log how they're feeling

## Stack

React and Vite, Firebase Firestore, Gemini API.

## Run it

Needs Node.js and a Gemini API key.

```
git clone https://github.com/Victor2275/HOTHproject.git
cd HOTHproject/frontend
npm install
echo "VITE_GEMINI_API_KEY=your_key" > .env
npm run dev
```

To use your own database, replace the Firebase config in `frontend/src/firebase.js`.
