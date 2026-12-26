# Schedulix AI: Automatic Timetable Generator
 
Schedulix AI builds weekly timetables for universities, schools and colleges. It never places a teacher, section or room in two classes at once. If a session cannot fit within the limits, it is reported as unassigned.
 
## Features
 
- Clash-free scheduling across teachers, sections and rooms
- Theory and lab rooms matched by type and seating capacity
- 3 credit hour theory split into 2 hour and 1 hour blocks on different days
- Continuous lab blocks (3 hours by default)
- Daily load limits for teachers and sections, with a workload balance score
- Multiple departments, plus university and school/college modes
- Validation for manual lecture edits and swaps
- User registration with admin-approved access
 
## How it works
 
Each lecture block is assigned a day, start time and room. Hard rules remove invalid options, then a penalty score picks the best remaining one.
 
| Part | Scheduling method |
|---|---|
| `server.ts` (used by the web app) | Greedy heuristic: longest blocks and labs are placed first |
| `backend/engine.py` (FastAPI) | DSatur graph colouring: the most constrained block is placed first |
 
## Tech stack
 
React, TypeScript, Vite, Tailwind CSS, Express, Python, FastAPI, Pydantic
 
## Run locally
 
Web app (needs Node.js):
 
```bash
git clone https://github.com/moizcoder01/Schedulix-AI-.git
cd Schedulix-AI-
npm install
npm run dev
```
 
Open http://localhost:3000
 
Python API (optional):
 
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```
 
API docs: http://127.0.0.1:8000/docs
 
## Author
 
Hafiz Muhammad Moiz Khan ([@moizcoder01](https://github.com/moizcoder01))
 
