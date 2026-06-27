# Women-In-Race
A data-driven sports-tech platform celebrating Indian women achievers in sports, science, and tech — with AI-powered inspiration, live scores, and India's first interactive women's sports achievement map.
💡 Why This Project?

Every engineering student preparing for placements faces the same problem — they don't know where to start, what to learn, and how to track progress. Generic YouTube playlists and scattered resources waste months of preparation time.

SkillBuilder solves this with personalized roadmaps based on job role and skill level, curated video resources for every topic, and a progress tracking system that keeps students accountable.

✨ Features

👤 Onboarding & Personalization


3-step onboarding wizard — college, branch, year, job aim, skill selection
Job-role based skill recommendations (Software Developer, Data Scientist, DevOps, App Developer, Core Engineering, Product Manager)
Pre-selected recommended skills based on career goal
All data saved to Firebase Firestore per user account

🗺️ Personalized Skill Roadmaps

10 skills covered: DSA, Web Development, Python, Java, React, App Development, Core CS Subjects, Cloud Computing, System Design, Machine Learning
Phase-wise structured roadmaps for each skill
DSA has 3 levels — Beginner, Intermediate, Advanced — with different roadmaps per level
Every topic has:

✅ Checkbox to mark complete (saved to Firestore)
🎥 Curated YouTube video link (specific videos, not search results)
📝 Personal notes text area (saved to Firestore)
Difficulty badge — Easy / Medium / Hard


📊 Progress Trackin

Per-topic completion tracked in Firestore per user
Phase progress bar (X/Y topics done per phase)
Overall skill progress bar
Dashboard stats — topics completed, skills in progress, quizzes taken
🔥 Daily streak counter — increments on consecutive daily visits, resets on missed days


🧪 Quiz System


8-question MCQ quiz per skill, 5 randomly selected per attempt
Instant feedback — green for correct, red for wrong
Best score and total attempts tracked in Firestore
Available for all 10 skills

🔐 Authentication

Firebase Email/Password and Google Sign-In
Protected routes — dashboard inaccessible without login
Password reset via email
New users → onboarding, returning users → dashboard directly


🎨 Dashboard


Personalized greeting (morning/afternoon/evening)
Daily motivational quote (rotates by day of week)
Skill summary cards with progress bars
Collapsible sidebar on mobile
Reset progress option with confirmation modal



🛠️ Tech Stack

LayerTechnologyFrontendReact 18 + ViteStylingTailwind CSS v3RoutingReact Router v6AuthenticationFirebase Auth (Google + Email)DatabaseFirebase Firestore (NoSQL)IconsLucide ReactHostingFirebase Hosting
