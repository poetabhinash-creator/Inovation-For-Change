# 🌟 Inovativation For Change — NGO Website

A full-stack multipage website for the **Inovativation For Change** NGO, empowering children through performing arts.

---

## 📁 Project Structure

```
inovativation-for-change/
├── server.js               ← Express backend
├── package.json
└── public/
    ├── index.html          ← Homepage
    ├── about.html          ← About Us
    ├── programs.html       ← Programs (Poetry, Dance, Speech, Singing, Drama, Comedy)
    ├── gallery.html        ← Filterable Photo Gallery
    ├── join.html           ← Enroll / Volunteer / Donate
    ├── contact.html        ← Contact + FAQ
    ├── css/
    │   ├── style.css       ← Global styles (nav, footer, typography)
    │   ├── home.css
    │   ├── about.css
    │   ├── programs.css
    │   ├── gallery.css
    │   ├── join.css
    │   └── contact.css
    └── js/
        └── main.js         ← Shared JS (toast, reveal, counter)
```

---

## 🚀 Setup & Run

### Prerequisites
- **Node.js** v18+ installed

### Steps

```bash
# 1. Navigate into the project
cd inovativation-for-change

# 2. Install dependencies
npm install

# 3. Start the server
npm start

# 4. Open in browser
# → http://localhost:3000
```

For development with auto-restart:
```bash
npm run dev
```

---

## 🌐 Pages

| Route        | Page              |
|--------------|-------------------|
| `/`          | Homepage          |
| `/about`     | About Us          |
| `/programs`  | Programs          |
| `/gallery`   | Gallery           |
| `/join`      | Join / Donate     |
| `/contact`   | Contact Us        |

---

## 🔌 API Endpoints

| Method | Route           | Description              |
|--------|-----------------|--------------------------|
| POST   | `/api/register` | Child enrollment / volunteer signup |
| POST   | `/api/contact`  | Contact form submission  |
| POST   | `/api/donate`   | Donation pledge          |
| GET    | `/api/stats`    | Returns NGO statistics   |

---

## 🎨 Design System

- **Colors:** Deep Indigo · Saffron Gold · Coral · Mint
- **Fonts:** Playfair Display (headings) · DM Sans (body) · Space Mono (labels)
- **Features:** Responsive, animated hero orbit, scroll reveals, counter animation, filterable gallery, toast notifications

---

## 🚀 Production Deployment

To deploy to production:

1. **Replace in-memory arrays** in `server.js` with a real database (MongoDB / PostgreSQL)
2. **Add real email sending** via Nodemailer or SendGrid for form notifications
3. **Add payment gateway** (Razorpay / PayU) for the donation flow
4. **Deploy** to services like Railway, Render, Heroku, or a VPS
5. **Replace emoji placeholders** in Gallery with real photos

---

*Built with ❤️ for the children of Inovativation For Change.*
