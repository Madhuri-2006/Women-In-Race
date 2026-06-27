# Women-In-Race
A data-driven sports-tech platform celebrating Indian women achievers in sports, science, and tech — with AI-powered inspiration, live scores, and India's first interactive women's sports achievement map.
💡 Why This Project?

Women's sports receives less than 11% of total media coverage in India despite winning comparable Olympic medals to men. There was no single platform tracking Indian women's achievements across sports, science, and tech together.

Women In Race was built to close that gap — combining real sports data, AI technology, and data visualization to tell the stories that mainstream media ignores.


✨ Features

🏅 Athlete Profiles


10+ detailed Indian women athlete profiles (PV Sindhu, Mary Kom, Mirabai Chanu, Hima Das and more)
Career journey timelines, medal records, personal struggles and current status
Community letters — users can write and read messages of support to athletes (Firebase)
Bookmark favourite athletes (saved to Firestore per user account)


📺 Live Sports Scores


Women's cricket live scorecard UI (India Women's matches)
Recent results across cricket, badminton, tennis and athletics
Upcoming match schedule


🔬 Science & Tech Legends


Profiles of Indian women in science (Kalpana Chawla, Tessy Thomas, Ritu Karidhal)
Tech leaders (Falguni Nayar, Indra Nooyi)
Career journey timelines and impact stories


📊 Gap Dashboard — The Data Story


4 interactive data visualizations built with Recharts:

Olympic medals: India Women vs Men (2004–2020)
Media coverage gap: 89% men vs 11% women
Brand endorsement gap (₹ Crore comparison)
Women's participation growth by sport (2000–2020)



Shareable dashboard with copy link feature


🗺️ Map of Champions


Interactive India map built with React Simple Maps
Each state colored by number of women champions produced
Click any state → see all athletes from that state with sport and achievement
States covered: Manipur, Telangana, Haryana, Assam, Maharashtra, Odisha, Kerala and more


🤖 AI Inspire Me — The Showstopper


Powered by Anthropic Claude API
User enters their personal struggle, field, and what they need most
AI matches them to the ONE athlete whose journey resonates with their specific situation
Generates a personalized 200-word emotional message connecting the user's story to the athlete's
Never gives a generic response — every output is unique


📅 Achievements Feed


Chronological feed of recent wins, records, and milestones
Filter by sport type
Importance badges for high-impact achievements


🎯 Career Hub


How to become a professional athlete in India (SAI, TOPS scheme, sports quota jobs)
Women in STEM career paths (ISRO, DRDO, IITs)
Scholarships table (Pragati, INSPIRE, Indira Gandhi, Santoor)
Motivational quotes wall from women achievers


🔐 Authentication


Google Sign-In and Email/Password via Firebase Auth
Protected routes — community features require login
User bookmarks and letters saved per account in Firestore
