# Instagram-like Clone (Frontend Prototype)

Overview
- A production-ready, frontend-only Instagram-like clone with a feed, explore, profiles, and a mock messaging UI.
- Built with 100% Tailwind CSS classes (via CDN) and lightweight vanilla JavaScript to simulate interactions (likes, comments, simple DMs).
- Pages are static HTML files that demonstrate a realistic UX and navigation between core sections.

What’s Included
- index.html: Home feed with posts, stories and interactions
- explore.html: Explore grid with like interactions
- profile.html: User profile with a grid of posts
- messages.html: Mock direct messages interface
- README.md: This file

How to Run
- You can run this locally by opening the files in your browser.
- For easier testing, you can serve the folder with a simple static server:
  - node http-server (npm install -g http-server) then run: http-server
  - python -m http.server (Python 3)

Notes & Assumptions
- This is a frontend prototype. There is no backend or user authentication implemented.
- Likes, comments, and simple messages are persisted in localStorage for demonstration purposes.
- All images are placeholders in the template (use the provided https://images.unsplash.com/photo-1756758766175-f2c47d40d646?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3ODkyNDZ8MHwxfHNlYXJjaHw5fHwuLi58ZW58MHwwfHx8MTc1OTQyNzU1OXww&ixlib=rb-4.1.0&q=80&w=1080 placeholders or replace with real URLs during integration).

Design & Accessibility
- Semantic HTML5 structure with header, nav, main, sections, and article where appropriate.
- All images include descriptive alt attributes.
- Responsive, mobile-first layout using Tailwind utility classes.
- Keyboard accessible interactions for clickable controls.

Future Enhancements (optional)
- Hook up a real backend (e.g., REST/GraphQL) and real-time features (WebSocket).
- Implement authentication, notifications, and a full DM system.
- Add stories, reels, richer post editing/upload flow, and user onboarding.
