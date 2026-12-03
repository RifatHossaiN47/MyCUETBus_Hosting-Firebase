# 🌐 MyCUETBus Web Portal & Distribution Service

The official web portal and release distribution platform for **[MyCUETBus](https://github.com/RifatHossaiN47/MyCUETBus)** — a **REVEKEN Systems** IoT & campus mobility platform engineered for Chittagong University of Engineering & Technology (CUET).

Deployed on **Firebase Hosting** (`https://mycuetbus.web.app/`) with automated CI/CD via **GitHub Actions**.

- **Live Portal:** [mycuetbus.web.app](https://mycuetbus.web.app/)
- **Publisher:** [REVEKEN](https://reveken.web.app/) (`REVEKEN Systems · IoT`)
- **Founding Architect:** [Md. Rifat Hossen](https://rifathossen47.web.app/)

---

## 📌 What This Repository Does

1. **Monochrome Student Download Portal (`public/index.html`)**: Swiss monochrome **REVEKEN** interface where CUET students and drivers can download the signed Android APK directly and inspect system telemetry.
2. **In-App Update Endpoint (`public/version.json`)**: Serves the live version manifest (`Cache-Control: no-cache, no-store, must-revalidate`) queried by the mobile app on startup.
3. **Automated Deployment**: GitHub Actions (`firebase-hosting-merge.yml`) publishes updates to Firebase Hosting CDN on merge to `main`.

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

## 📂 Project Structure

```
MyCUETBusDeployFIREBASE/
├── .github/workflows/
│   ├── firebase-hosting-merge.yml         # Auto-deploy to live site on merge
│   └── firebase-hosting-pull-request.yml  # PR preview channel deployment
├── public/
│   ├── brand/                             # Sealed REVEKEN #281 Crest, Wordmark, Lockup SVGs & reveken-motion.css
│   ├── index.html                         # REVEKEN monochrome MyCUETBus portal
│   ├── 404.html                           # Monochrome error page
│   ├── version.json                       # Live update manifest for mobile app
│   ├── icon.png                           # MyCUETBus Android app icon
│   ├── favicon.svg / favicon.ico / og-image-1200x630.png
├── .firebaserc                            # Firebase project binding (mycuetbus)
├── firebase.json                          # Hosting config & security/no-cache headers
├── LICENSE                                # MIT License
└── README.md                              # Repository documentation
```

---

## 🚀 Releasing a New Version

1. **Update `public/version.json`**:
   ```json
   {
     "version": "X.X.X",
     "updateUrl": "https://mycuetbus.web.app"
   }
   ```
2. **Update `public/index.html`** download `href` (or let `/version.json` dynamically update displayed badges while updating the APK URL).
3. **Deploy** via `firebase deploy --only hosting --project mycuetbus` or push to `main`.

---

## 🔗 Related Ecosystem

- **REVEKEN Headquarters:** [reveken.web.app](https://reveken.web.app/) (`github.com/reveken-hq`)
- **Architect Portfolio:** [rifathossen47.web.app](https://rifathossen47.web.app/)
- **Mobile App Source:** [github.com/RifatHossaiN47/MyCUETBus](https://github.com/RifatHossaiN47/MyCUETBus)
- **MQTT Hardware Bridge:** [github.com/RifatHossaiN47/mycuetbus-mqtt-bridge](https://github.com/RifatHossaiN47/mycuetbus-mqtt-bridge)

---

## 👨‍💻 Founding Architect

**Md. Rifat Hossen**  
B.Sc. in CSE, Chittagong University of Engineering & Technology (CUET)  
Founding Architect — [REVEKEN](https://reveken.web.app/) · [Portfolio](https://rifathossen47.web.app/)  

- Email: [rifat8851@gmail.com](mailto:rifat8851@gmail.com) | [revekenhq@gmail.com](mailto:revekenhq@gmail.com)
- LinkedIn: [rifathossain47](https://www.linkedin.com/in/rifathossain47/)
- GitHub: [@RifatHossaiN47](https://github.com/RifatHossaiN47)

---

## 📄 License

Licensed under the MIT License. See [LICENSE](LICENSE).
