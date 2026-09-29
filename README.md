# 🌐 MyCUETBus Web Portal & Distribution Service

The official web portal and release distribution platform for [MyCUETBus](https://github.com/RifatHossaiN47/MyCUETBus) — a real-time university bus tracking system built for Chittagong University of Engineering & Technology (CUET).

Deployed on **Firebase Hosting** with automated CI/CD via **GitHub Actions**.

🔗 **Live Portal**: [mycuetbus.web.app](https://mycuetbus.web.app/)

---

## 📌 What This Repository Does

While the core mobile application code is located in the [MyCUETBus repository](https://github.com/RifatHossaiN47/MyCUETBus), this repository manages the web distribution and update infrastructure:

1. **Student Download Portal**: A fast, responsive web portal where CUET students and drivers can download the latest Android APK directly without needing third-party app stores.
2. **In-App Update Endpoint (`version.json`)**: Serves the version manifest that the mobile application queries on launch to check for updates.
3. **Automated Deployment**: GitHub Actions workflow automatically tests and publishes updates to the live Firebase CDN on every push to `main`.

---

## 📱 Current Release Details

| Specification | Details |
| :--- | :--- |
| **Current Version** | `v5.0.0` |
| **Package Size** | ~112 MB |
| **Compatibility** | Android 6.0 (API 23) and above |
| **Direct APK File** | [`MyCUETBusV5.apk`](https://github.com/RifatHossaiN47/MyCUETBus/releases/download/v5.0.0/MyCUETBusV5.apk) |
| **Version Manifest** | [`/version.json`](https://mycuetbus.web.app/version.json) |

---

## 🏗️ System Workflow

```
[ Developer / CI ] 
       │
       ▼ (git push main)
[ GitHub Actions ] ──► Deploy ──► [ Firebase Hosting CDN ] (mycuetbus.web.app)
                                         │
                   ┌─────────────────────┴─────────────────────┐
                   ▼                                           ▼
          [ Student / Driver ]                        [ MyCUETBus App ]
      Visits portal & downloads                   Fetches /version.json
    latest APK via GitHub Releases                to check for updates
```

---

## 🛠️ Tech Stack

- **Hosting & CDN**: Firebase Hosting (SSL, HTTP/2, global CDN caching)
- **Frontend**: Clean Semantic HTML5, Vanilla CSS3, Vanilla JavaScript
- **CI/CD Pipeline**: GitHub Actions (`firebase-hosting-merge.yml`, `firebase-hosting-pull-request.yml`)
- **Distribution**: GitHub Releases integration for direct APK downloads

---

## 📂 Project Structure

```
MyCUETBusDeployFIREBASE/
├── .github/workflows/
│   ├── firebase-hosting-merge.yml         # Auto-deploy to live site on merge
│   └── firebase-hosting-pull-request.yml  # PR preview channel deployment
├── public/
│   ├── index.html                         # Download portal landing page
│   ├── 404.html                           # Custom 404 error page
│   ├── version.json                       # Remote version manifest for mobile app
│   ├── icon.png                           # App logo asset
│   └── KrakenByte2.png                    # Organization branding logo
├── .firebaserc                            # Firebase project binding (mycuetbus)
├── firebase.json                          # Firebase Hosting configuration
├── LICENSE                                # MIT License
└── README.md                              # Repository documentation
```

---

## 💻 Local Setup

To preview or modify the landing page locally:

### 1. Prerequisites
- [Node.js](https://nodejs.org/) (v16+)
- Firebase CLI: `npm install -g firebase-tools`

### 2. Run Locally
```bash
# Clone the repository
git clone https://github.com/RifatHossaiN47/MyCUETBusDeployFIREBASE.git
cd MyCUETBusDeployFIREBASE

# Authenticate with Firebase
firebase login

# Start local server
firebase serve
```
Open `http://localhost:5000` in your browser.

---

## 🚀 Releasing a New Version

When releasing an updated APK:

1. **Update `public/version.json`**:
   ```json
   {
     "version": "X.X.X",
     "updateUrl": "https://mycuetbus.web.app"
   }
   ```

2. **Update `public/index.html`**:
   - Update the download `href` to point to the new GitHub release APK.
   - Update the version string and size in the info section.

3. **Deploy**:
   ```bash
   git add .
   git commit -m "release: bump download portal to vX.X.X"
   git push origin main
   ```
   GitHub Actions will automatically deploy the changes to the live site.

---

## 🔗 Related Repositories

- 📱 **[MyCUETBus Mobile App](https://github.com/RifatHossaiN47/MyCUETBus)**: Core React Native / Expo application for students and drivers.
- 📡 **[MyCUETBus MQTT Bridge](https://github.com/RifatHossaiN47/mycuetbus-mqtt-bridge)**: IoT telemetry bridge syncing hardware GPS trackers with Firebase Realtime Database.

---

## 👨‍💻 Author

**MD Rifat Hossain**  
Chittagong University of Engineering & Technology (CUET)  
KrakenByte Technologies  

- GitHub: [@rifathossain47](https://github.com/rifathossain47)  
- Email: [rifat8851@gmail.com](mailto:rifat8851@gmail.com)  
- LinkedIn: [rifathossain47](https://www.linkedin.com/in/rifathossain47/)  

---

## 📄 License

Distributed under the [MIT License](LICENSE).
