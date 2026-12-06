🏋️ GymGenie – Your AI-Powered Fitness Companion

GymGenie is an AI-powered fitness application designed to make fitness management smarter, easier, and more personalized.

Whether you're working out at the gym, exercising at home, or following a routine in your hostel, GymGenie helps you manage workouts, diet recommendations, and fitness progress in one place.

🌐 Live Demo

🚀 Explore GymGenie here:

"https://gym-genie-mu.vercel.app/" (https://gym-genie-mu.vercel.app/)

Experience the GymGenie application and explore its fitness management features.

---
✨ Features

💪 AI-Powered Workout Recommendations

- Personalized workout suggestions.
- Multiple workout categories:
  - Upper Body
  - Lower Body / Leg Day
  - Full Body
  - Cardio
  - Yoga
- Daily workout recommendations.
- Workout completion tracking.

🥗 AI-Powered Diet Planner

- AI-generated daily diet recommendations.
- Breakfast, lunch, snacks, and dinner sections.
- Meal completion tracking.
- Daily diet information stored in Supabase.

📊 Progress Tracking

- Track workout activity.
- Monitor fitness progress.
- Maintain workout streaks.
- Track calories and workout history.
- Visualize progress through graphs.

👤 User Management

- User authentication.
- Individual user progress.
- Personalized fitness information.
- Cloud-based data storage.

🎨 User Interface

- Modern and responsive interface.
- Light and dark theme support.
- Green neon-inspired visual elements.
- Dedicated workout, diet, and progress dashboards.

🛠️ Tech Stack

Technology| Purpose
React.js| Frontend development
Vite| Frontend development server and build tool
JavaScript| Application logic
CSS| Styling and responsive UI
Node.js| Backend runtime
Express.js| Backend API
Supabase| Database and authentication
AI API| AI-powered workout and diet recommendations
Vercel| Frontend hosting
Render| Backend hosting

🏗️ Project Architecture

GymGenie/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── assets/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── routes/
│   │   └── services/
│   ├── package.json
│   └── server.js
│
└── README.md

Note: This is a high-level structure. Adjust folder names to match the actual repository.

🗄️ Database

GymGenie uses Supabase for cloud-based data management.

Main database tables include:

- Users: User-related information.
- DailyDiet: Stores daily diet recommendations and meal completion status.
- Progress: Stores fitness progress, workout history, streaks, and calories.
- DailyWorkout: Stores daily AI-generated workout recommendations.

⚙️ Installation and Setup

1. Clone the repository

git clone https://github.com/samarthshet91-oss/GYM-Geine.git

2. Navigate to the project

cd GYM-Geine

3. Setup Frontend

cd frontend
npm install
npm run dev

4. Setup Backend

Open another terminal:

cd backend
npm install
npm run dev

5. Environment Variables

Configure the required environment variables in the frontend and backend ".env" files.

Frontend ("frontend/.env")

VITE_API_URL=YOUR_BACKEND_URL

Backend ("backend/.env")

PORT=5000
SUPABASE_URL=YOUR_SUPABASE_URL
SUPABASE_SERVICE_ROLE_KEY=YOUR_SUPABASE_SERVICE_ROLE_KEY

Add the AI provider credentials required by your backend services.

Important: Never upload API keys, service-role keys, or other secrets to GitHub.

☁️ Deployment

GymGenie uses the following deployment architecture:

- Frontend: Vercel
- Backend: Render
- Database: Supabase

Configure the production environment variables in the respective hosting platforms.

🔮 Future Enhancements

- Advanced fitness analytics.
- Long-term fitness history.
- Improved AI-powered personalization.
- Enhanced progress visualization.
- More workout categories and fitness routines.
- Improved mobile responsiveness.

👨‍💻 Developer

Samarth Shet

B.E. – Artificial Intelligence and Data Science

GitHub: "@samarthshet91-oss" (https://github.com/samarthshet91-oss)

---

⭐ Acknowledgement

GymGenie is a personal project developed to explore the integration of Artificial Intelligence, web development, cloud databases, and personalized fitness management.

Train Smart. Eat Better. Track Progress.

GymGenie – Your Fitness Journey, Simplified.
