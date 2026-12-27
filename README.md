# BlinkChat

A real-time chat and video calling app for language partners. You sign up, say which languages you speak and want to learn, add friends, then message or call them.

## Features

- **Accounts:** email and password sign up, hashed passwords, and a JWT kept in a cookie for 7 days
- **Onboarding:** new users complete their profile before they reach the app
- **Friends:** suggested users, friend requests and a notifications page
- **Chat and video calls:** powered by [Stream](https://getstream.io/)
- **Themes:** 32 to choose from

## Built with

| Part | Tools |
| --- | --- |
| Frontend | React, Vite, Tailwind CSS, daisyUI, TanStack Query, Zustand |
| Backend | Node.js, Express, JWT, bcrypt |
| Database | MongoDB with Mongoose |
| Chat and video | Stream Chat and Stream Video |

## Run it on your computer

You need Node.js, a MongoDB database and a free Stream account.

**1. Get the code**

```bash
git clone https://github.com/Farwa-Khalid/Blink-Chat.git
cd Blink-Chat
```

**2. Create `Backend/.env`**

```
PORT=5001
MONGO_URI=your_mongodb_connection_string
JWT_SECRET_KEY=any_long_random_text
STEAM_API_KEY=your_stream_api_key
STEAM_API_SECRET=your_stream_api_secret
```

The code spells the two Stream names `STEAM_`, so keep that spelling. The port must be 5001 because the frontend calls that address.

**3. Create `Frontend/.env`**

```
VITE_STREAM_API_KEY=your_stream_api_key
```

**4. Start the backend**

```bash
cd Backend
npm install
npm run dev
```

**5. Start the frontend in a second terminal**

```bash
cd Frontend
npm install
npm run dev
```

Open http://localhost:5173.

## API

| Method | Route | What it does |
| --- | --- | --- |
| POST | `/api/auth/signup` | Create an account |
| POST | `/api/auth/login` | Log in |
| POST | `/api/auth/logout` | Log out |
| POST | `/api/auth/onboarding` | Save the profile |
| GET | `/api/auth/me` | Get the logged-in user |
| GET | `/api/users` | Suggested users |
| GET | `/api/users/friends` | Your friends |
| POST | `/api/users/friend-request/:id` | Send a friend request |
| PUT | `/api/users/friend-request/:id/accept` | Accept a request |
| GET | `/api/users/friend-requests` | Requests you received |
| GET | `/api/users/outgoing-friend-requests` | Requests you sent |
| GET | `/api/chat/token` | Get a Stream token |

Everything except sign up, log in and log out needs a logged-in user.

## Author

Farwa Khalid: [Portfolio](https://farwa-khalid.github.io/) | [LinkedIn](https://www.linkedin.com/in/farwakhalid-dev/)
