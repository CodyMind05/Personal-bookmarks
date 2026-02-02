 Personal-bookmarks
A simple, elegant , smart web app to save and organize your personal bookmarks
Got it, Trishit 👍. Since you want a GitHub-ready README that’s well-organized and professional, I’ll reframe your detailed document into a concise, structured format that fits GitHub conventions. This version will highlight features, installation, usage, and contribution guidelines—while keeping it clean and developer-friendly.



 🌟 Personal Bookmarks

A beautiful, professional centralized browser homepage that automatically imports, organizes, and synchronizes all your bookmarks across browsers and devices.



 ✨ Features

- Grouped Bookmarks – Organize into categories & subgroups  
- Smart Categorization – Auto-detect website type (200+ sites)  
- Auto-Import – One-click import from Chrome, Edge, Brave, Opera, Vivaldi  
- Multi-Device Sync – Export/Import JSON across devices  
- Web & Bookmark Search – Real-time search with multiple engines  
- Themes – Default, Light, Night modes  
- Customization – Colors, backgrounds, hover descriptions  
- Responsive Design – Works on all screen sizes  
- Validation Tool – Auto-fix misplaced bookmarks  
- Quick Add – Bookmarklet & floating button  



 🚀 Installation

 Option 1: Local File (Simplest)
1. Build project:  
   bash
   npm run build
   
2. Open dist/index.html in your browser  
3. Set as homepage in browser settings  

 Option 2: Local Hosting
bash
cd dist
python -m http.server 8080
 or
npx serve dist -p 8080

Set homepage to: http://localhost:8080

 Option 3: Deploy Online
- Netlify  
  bash
  netlify deploy --prod --dir=dist
  
- Vercel  
  bash
  vercel --prod
  
- GitHub Pages  
  bash
  gh-pages -d dist
  



 📥 Import Bookmarks

 Method 1: Auto-Import (Chromium browsers)
- Click Sync → Auto-Import from Browser

 Method 2: HTML File Import (All browsers)
- Export bookmarks from browser  
- Import via Sync → Import Bookmarks File (HTML)  

 Method 3: Browser Extension (Optional)
- Install extension for real-time sync  



 📊 Categories

- Development  
- Design  
- Video Editing  
- Social Media  
- Shopping  
- News & Media  
- Education  
- Productivity  
- Entertainment  
- Finance  

(40+ subgroups, 200+ pre-categorized sites)



 🎨 Themes

- Default – Purple gradient, glass cards  
- Light – Clean white, minimalist  
- Night – Dark mode, amber accents  

Switch anytime via theme icons (☀️ 🖥️ 🌙).



 🔐 Privacy

- Data stored locally (localStorage)  
- No external servers or tracking  
- No account required  
- Export/import anytime  



 🛠️ Tech Stack

- React 18  
- TypeScript  
- Vite  
- Tailwind CSS  
- Lucide React Icons  



 📂 Project Structure


personal-bookmarks/
├── dist/                 Built app
├── src/
│   ├── components/       React components
│   ├── utils/            Storage & categorization
│   ├── App.tsx
│   └── main.tsx
├── README.md




 🤝 Contributing

1. Fork the repo  
2. Create a feature branch (git checkout -b feature-name)  
3. Commit changes (git commit -m "Add feature")  
4. Push branch (git push origin feature-name)  
5. Open a Pull Request  



 📄 License

Open source – free for personal or commercial use.



 🙏 Credits
 
Built with ❤️ by Trishit using modern web technologies.



