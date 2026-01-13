MB Video Web
MB Video Web is a web application for video uploading, streaming, and management. Users can browse categorized content while admins control uploads and moderation.

Features
Video upload with categorization and search/filter options.

Player controls: play/pause, volume, quality selector, and timeline.

Admin dashboard for adding, editing, or deleting videos and categories.

Share videos easily across platforms; supports smart TV playback.

Prerequisites
Node.js (v18+) and npm/yarn installed.

Video storage setup (e.g., local or cloud like AWS S3).

Database (e.g., MongoDB or PostgreSQL) for metadata.

Installation
Clone the repo: git clone <your-repo-url>.

Navigate: cd mb-video-web.

Install: npm install.

Environment: Copy .env.example to .env and fill values (e.g., DB_URI, PORT).

Run: npm run dev for development or npm start for production.

Usage
Access at http://localhost:3000.

Upload videos via admin panel.

Embed previews in Markdown: <video src="/videos/demo.mp4" controls width="640"></video>.

Tech Stack
Component	Technology
Frontend	HTML5 Video, React/Vanilla JS
Backend	Node.js/Express
Database	MongoDB
Storage	Local or Cloud
Contributing
Fork, branch, commit changes, and submit a pull request. Focus on video optimization and security.

License
MIT License - free to use and modify.
