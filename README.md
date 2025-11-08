🏁 FastMarks – Government Result Traffic Optimizer

Smart, scalable, and high-performance government results portal built collaboratively to handle heavy traffic during result releases.

📌 Project Overview

FastMarks aims to solve the biggest issue in government result portals — website crashes during high-traffic events.
We’re building a scalable backend, efficient caching system, and optimized frontend to ensure users always get instant results.

🧩 Tech Stack

Frontend: React / Next.js (Fast Rendering)

Backend: Node.js (Express) / Prisma / PostgreSQL

Caching Layer: Redis / CDN (for performance)

Deployment: Docker, Render / AWS / Vercel

Version Control: Git + GitHub

👥 Collaboration Setup (Read Carefully)
Step 1: Accept GitHub Invite

Go to this repo link:
👉 https://github.com/Vani21-ps/FastMarks

Accept the collaborator invitation.

Step 2: Clone the Repository
git clone https://github.com/Vani21-ps/FastMarks.git


Then open it in VS Code.

Note: The folder name inside VS Code is vs code, so make sure you’re working inside that directory.

Step 3: Set Up Environment Variables

In your local vs code folder, you’ll already find a .env file (no .env.example provided).

🧠 Update .env with your own credentials, like:

DATABASE_URL=your_database_url_here
REDIS_URL=your_redis_url_here
PORT=5000


Each team member should not commit personal credentials to GitHub.
(Use .gitignore to protect .env from being pushed.)

Step 4: Install Dependencies

Run this in your terminal:

npm install

Step 5: Start the Server
npm start


Once running, check:

http://localhost:5000

tep 7: Document Your Progress

After completing your part:

Open this README.md file.

Scroll to the “Team Progress Log” section below.

Add:

Your name

What part you worked on

Your ChatGPT link (for reference to your generated code/discussion)

Brief summary of what you completed

📝 Example Entry:

### 🧑‍💻 Vani Jain
- Worked on: Core backend setup (Express + Prisma + PostgreSQL)
- ChatGPT Link: [Chat Session](https://chat.openai.com/share/xyz123)
- Summary: Created database schema, set up Prisma, and connected backend routes.

🚀 Team Progress Log

Add your updates here 👇

🧑‍💻 Vani Jain

Worked on: Initial backend structure, repo setup, environment config, and README.

ChatGPT Link: Chat Session

Summary: Created base project setup, added .env instructions, and initialized documentation.

⚙️ Git Workflow

To avoid conflicts, follow this Git process:

# Create your own branch
git checkout -b yourname-feature

# After making changes
git add .
git commit -m "Added my feature"

# Push to your branch
git push origin yourname-feature

# Then create a Pull Request on GitHub