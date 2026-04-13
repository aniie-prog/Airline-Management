# Airline-Management (AeroDesk)

A simple flight-management & booking MVP with Node.js, Express, MongoDB and a lightweight static frontend.

**Tech stack:** Node.js, Express, MongoDB, Vanilla JS, HTML/CSS

**Features**
- Flight listing and availability
- CRUD for flights (admin)
- Simple booking flow (user)
- Seed data included for demo

**Prerequisites**
- Node.js 16+ (18 recommended)
- npm
- MongoDB (local 127.0.0.1:27017 or Atlas)
- Git (for pushing to GitHub)

**Environment**
Create a `.env` or export the environment variables below before starting the server:

```bash
# Unix / macOS / WSL
export MONGO_URI="mongodb+srv://<user>:<pass>@cluster0..."
export MONGO_URI_NON_SRV="mongodb://<user>:<pass>@host:port" # optional
export DB_NAME="aerodesk"
export PORT=3000

# Windows PowerShell
$env:MONGO_URI = "mongodb+srv://<user>:<pass>@cluster0..."
```

**Quick start (local)**

```bash
# clone repository
git clone https://github.com/aniie-prog/Airline-Management.git
cd Airline-Management/backend

# install backend deps
npm install

# development (auto-restarts with nodemon)
npm run dev

# production
npm start
```

Open your browser at `http://localhost:3000` (main app) or `http://localhost:3000/user.html` (user booking page).

**Frontend-only (static)**

If you only want to serve static frontend files (no API), you can open `backend/user.html` directly in the browser (API calls will not work), or run a tiny static server:

```bash
# serve using Node (install `serve` if needed)
npx serve backend

# or using Python 3
python -m http.server 8080 --directory backend
```

**API (summary)**

- `GET /api/flights`
- `GET /api/flights/:id`
- `POST /api/flights`
- `PUT /api/flights/:id`
- `DELETE /api/flights/:id`
- `PATCH /api/flights/:id/status`
- `GET /api/stats`
- `GET /api/flights/:id/availability`
- `POST /api/bookings`
- `GET /api/bookings?email=...`
- `GET /api/bookings/:id`
- `DELETE /api/bookings/:id`

**Notes**
- The backend serves the static frontend from the `backend/` folder.
- Seed flight data is automatically inserted when the `flights` collection is empty.
- For production, provide a MongoDB connection string via `MONGO_URI` or `MONGO_URI_NON_SRV`.

**Push to GitHub (your remote)**

Use the remote you provided:

```bash
git remote add origin https://github.com/aniie-prog/Airline-Management.git
git branch -M main
git add .
git commit -m "Initial commit: add project files and README"
git push -u origin main
```

If HTTPS prompts for credentials, create a personal access token and use it as the password, or configure SSH keys and push with an SSH remote.

**Codespaces & collaborators**

- To start a Codespace: open the repository on GitHub and click **Code → Open with Codespaces**, or create a new codespace from the Codespaces tab.
- To add collaborators: go to **Settings → Manage access → Invite a collaborator** in the GitHub repo UI.

**Suggested .gitignore**

```
node_modules/
.env
.DS_Store
*.log
```

**License**
Consider adding an `MIT` license if you plan to open-source this project.

---

Maintainers / contact: update this README with owner/maintainer details as needed.
