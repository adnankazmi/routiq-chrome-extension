#Routiq
Your time. Your task. Your environment.
Routiq is a task-oriented Chrome extension designed to help users organize their browsing environment around their planned activities.
Instead of simply blocking distracting websites, Routiq allows users to create task-specific workspaces with the websites and resources they need.

#Features
- Create task-specific workspaces.
- Add and manage approved websites.
- Start and manage focus sessions.
- Automatically open selected websites when a session starts.
- Restrict unapproved website navigation during active sessions.
- Manage session duration and activity.
- Store workspace and session data locally.

# Tech Stack
- TypeScript
- React
- JavaScript
- HTML5
- CSS3
- Tailwind CSS
- Chrome Extension Manifest V3
- Chrome Storage API
- Chrome Tabs API
- Chrome Alarms API
- Vite
- Lucide React

# Project Structure
- `src/` – Application source code and UI components.
- `public/` – Chrome extension manifest, background scripts and icons.
- `package.json` – Project dependencies and scripts.
- `vite.config.ts` – Build configuration.

# Installation for Development
Prerequisites: Node.js and Google Chrome.

1. Clone this repository.
2. Install dependencies:
   `npm install`
3. Build the project:
   `npm run build`
4. Open `chrome://extensions/` in Chrome.
5. Enable Developer mode.
6. Select Load unpacked.
7. Select the generated `dist` folder.

# Project Status
Routiq was developed as a prototype during a two-hour hackathon.
The project demonstrates a working implementation of task-based browser workspaces and focus-session functionality. It is an early-stage project and may evolve with further development.

# Future Improvements
- Google Calendar integration.
- Automatic activation of scheduled focus sessions.
- Improved session analytics.
- Enhanced workspace management.
- Further browser automation capabilities.

# Author
Developed independently during a hackathon organized by AWS Community Haripur at the University of Haripur.

