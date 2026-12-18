<div align="center">

# ✅ TaskMate

### Student Task & Assignment Manager

*Never miss a deadline again.*

![Platform](https://img.shields.io/badge/Platform-Android%207.0%2B-3DDC84?logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Language-Java-ED8B00?logo=openjdk&logoColor=white)
![UI](https://img.shields.io/badge/UI-XML%20%7C%20Material%203-4F46E5)
![Firebase](https://img.shields.io/badge/Backend-Firebase-FFCA28?logo=firebase&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green)

[Features](#-features) · [Screens](#-screens) · [Architecture](#-architecture) · [Quick start](#-quick-start) · [Docs](#-documentation)

</div>

---

## 📖 About

Students juggle assignments from many courses, and deadlines are announced in class, chat groups and portals. Work gets forgotten or started late.

**TaskMate** keeps every assignment in one place, shows what is due next, tracks progress and reminds you **24 hours before** each deadline. Data is stored in the cloud under your own account, so it survives a lost phone.

> Built for the **Open Ended Android App Development Lab**, Mobile Application Development course.

## ✨ Features

| | Feature | Details |
|---|---|---|
| 🔐 | **Login & Signup** | Firebase Authentication (email + password), password reset, stays signed in |
| 🏠 | **Dashboard** | Counts per status, completion bar, next deadline |
| ➕ | **Add assignment** | Title, subject, description, priority, status, date + time picker |
| 📋 | **View assignments** | RecyclerView with live updates from Firestore |
| ✏️ | **Edit & delete** | One form for add/edit, confirmation dialog for delete |
| ⏳ | **Deadline & status** | Pending, In Progress, Completed, and auto-calculated Overdue |
| 🔎 | **Search & filter** | Search by title/subject, filter chips |
| 🔔 | **Reminders** | Notification 24 h before the deadline (WorkManager) |
| 💬 | **Daily quote** | REST API call to dummyjson.com |
| 🌙 | **Dark mode** | Manual switch, remembered after restart |
| 🎨 | **Material You** | Dynamic colours on Android 12+ |
| 📴 | **Offline friendly** | Firestore cache syncs when you reconnect |

<details>
<summary><b>🎯 Lab requirements checklist (click to expand)</b></summary>

| Requirement | Where it is met |
|---|---|
| Minimum 3 screens | 5 Activities |
| Navigation with Intents | Dashboard → List → Add/Edit, with Intent extras |
| Data storage | Cloud Firestore + SharedPreferences |
| RecyclerView | `AssignmentListActivity` + `AssignmentAdapter` |
| Forms, buttons, dialogs | Login, signup, add/edit forms; delete and status dialogs |
| Advanced feature | Firebase Auth, notifications, REST API |
| Bonus: Dark Mode | ✅ |
| Bonus: Material You | ✅ |
| Bonus: Firebase Auth | ✅ |
| Bonus: REST API | ✅ |

</details>

## 📱 Screens

| Screen | Purpose |
|---|---|
| `LoginActivity` | Launcher screen, login, reset password |
| `SignupActivity` | Create an account |
| `MainActivity` | Home dashboard |
| `AssignmentListActivity` | Search, filter, change status, delete |
| `AddEditAssignmentActivity` | Add or edit an assignment |

<!-- Add your screenshots to the screenshots/ folder, then uncomment:
<p align="center">
  <img src="screenshots/login.png" width="22%" />
  <img src="screenshots/dashboard.png" width="22%" />
  <img src="screenshots/list.png" width="22%" />
  <img src="screenshots/add.png" width="22%" />
</p>
-->

## 🧱 Architecture

```mermaid
flowchart LR
    UI["UI layer<br/>Activities + XML + RecyclerView"] --> REPO["AssignmentRepository"]
    UI --> QUOTE["QuoteService (REST)"]
    UI --> SCHED["ReminderScheduler<br/>WorkManager"]
    REPO --> FS[("Cloud Firestore")]
    UI --> AUTH["Firebase Auth"]
    QUOTE --> API["dummyjson.com"]
    SCHED --> NOTIF["Local notification"]
```

<details>
<summary><b>📂 Project structure</b></summary>

```
TaskMate/
├── app/src/main/
│   ├── java/com/studenttask/manager/
│   │   ├── adapter/    AssignmentAdapter
│   │   ├── data/       AssignmentRepository, QuoteService
│   │   ├── model/      Assignment
│   │   ├── notify/     ReminderScheduler, ReminderWorker
│   │   ├── ui/         Login, Signup, Main, AssignmentList, AddEdit
│   │   └── util/       ThemePrefs, DateUtils
│   └── res/            layouts, themes (light + night), menu, icons
├── docs/               project report (PDF) and slides (PPTX)
├── firestore.rules     security rules
├── SETUP_GUIDE.md
└── requirements.md
```

</details>

<details>
<summary><b>🗄️ Database design</b></summary>

Path: `users/{uid}/assignments/{assignmentId}`

| Field | Type | Meaning |
|---|---|---|
| title | String | Required |
| subject | String | Course name |
| description | String | Optional |
| priority | String | Low / Medium / High |
| status | String | Pending / In Progress / Completed |
| dueAt | Long | Deadline (epoch ms) |
| createdAt | Long | Creation time |

*Overdue is calculated from the clock, never stored.* Security rules let each user access only their own documents.

</details>

## 🚀 Quick start

> Full details: [requirements.md](requirements.md) and [SETUP_GUIDE.md](SETUP_GUIDE.md)

1. **Clone**
   ```bash
   git clone https://github.com/<your-username>/TaskMate.git
   ```
2. **Create a Firebase project** and register an Android app with package name `com.studenttask.manager`.
3. **Download `google-services.json`** and put it in the `app/` folder (it is git-ignored on purpose).
4. In Firebase, enable **Authentication → Email/Password** and create a **Firestore** database. Paste [`firestore.rules`](firestore.rules) into the Rules tab and publish.
5. Open the folder in **Android Studio**, wait for Gradle sync, and press **Run ▶**.
6. For an APK: **Build → Build APK(s)**, found at `app/build/outputs/apk/debug/app-debug.apk`.

## 🧪 Test checklist

- [ ] Sign up, log out, log in
- [ ] Wrong password shows an error
- [ ] Add, edit, change status, delete an assignment
- [ ] Search and filter chips work
- [ ] Reminder arrives for a deadline within 24 h
- [ ] Dark mode choice is remembered
- [ ] Offline add syncs after reconnecting

## 📚 Documentation

- 📄 [Project report (PDF)](docs/TaskMate_Project_Report.pdf)
- 🎞️ [Presentation (PPTX)](docs/TaskMate_Presentation.pptx)

## 🔮 Future work

- 📷 Attach a photo of the assignment sheet
- 📅 Calendar view and study planner
- ⏰ Custom reminder time
- 👥 Shared class deadlines

## 👩‍💻 Author

**Rubab Waheed**
Reg. no. 242201041 · BSCS-5-A
Submitted to: Sir Uzair Hassan
Course: Mobile Application Development and Open Ended Lab

## 📄 License

Released under the [MIT License](LICENSE).

<div align="center">⭐ If this helped you, star the repo!</div>
