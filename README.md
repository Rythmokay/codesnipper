<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=42&duration=3500&pause=800&color=6366F1&center=true&vCenter=true&multiline=true&width=700&height=100&lines=%F0%9F%92%BB+MyRa.snippet" alt="MyRa.snippet" />
  <br/>
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=400&size=18&duration=3000&pause=1000&color=A78BFA&center=true&vCenter=true&width=600&lines=Algorithm+Study+Deck+%26+Playground;Code+Runner+%7C+PDF+Exporter+%7C+Admin+Panel;Built+with+Next.js+%2B+Prisma+%2B+Tailwind" alt="Subtitle" />
</div>

<br/>

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-7-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![jsPDF](https://img.shields.io/badge/jsPDF-PDF_Export-F40F02?style=for-the-badge&logo=adobe&logoColor=white)

</div>

---

## ✨ What is MyRa.snippet?

> A **premium algorithm study deck and playground** — manage DSA problems, write and run code in 6+ languages, build structured approaches (Brute Force → Better → Optimal), save test cases, and export beautifully formatted PDF study sheets with **syntax-highlighted code**.

<br/>

## 🏗️ Folder Structure

```
myra-snippet/
│
├── 📁 user-app/                    # User Playground (Port 3000)
│   ├── prisma/
│   │   └── schema.prisma           # DB models: User, Problem, Approach, TestCase, OTP
│   ├── public/uploads/             # Uploaded diagram images
│   └── src/
│       ├── app/
│       │   ├── login/              # Login page with OTP verification
│       │   ├── register/           # Registration page
│       │   ├── dashboard/
│       │   │   ├── page.tsx        # Main dashboard — problems list
│       │   │   ├── problems/       # Problems management page
│       │   │   ├── problem/[id]/   # Workspace: editor, code runner, test cases
│       │   │   ├── profile/        # User profile and settings
│       │   │   ├── pdf-export.tsx  # PDF generation with syntax highlighting
│       │   │   ├── problem-form.tsx
│       │   │   ├── profile-form.tsx
│       │   │   └── daily-tasks.tsx
│       │   ├── api/
│       │   │   ├── export/         # GET /api/export — PDF data endpoint
│       │   │   ├── run/            # POST /api/run — Code execution endpoint
│       │   │   └── upload/         # POST /api/upload — Image upload
│       │   └── actions/
│       │       ├── auth.ts         # Login, register, OTP, logout
│       │       ├── problems.ts     # CRUD for problems, approaches, test cases
│       │       └── profile.ts      # Profile updates
│       └── lib/
│           ├── prisma.ts           # Prisma client singleton
│           └── email.ts            # OTP email sender
│
├── 📁 admin-app/                   # Admin Panel (Port 3001)
│   ├── prisma/
│   │   └── schema.prisma           # Same schema (shared DB)
│   └── src/
│       ├── app/
│       │   ├── page.tsx            # Admin login
│       │   ├── dashboard/
│       │   │   ├── page.tsx        # User management table
│       │   │   ├── edit/[id]/      # Edit user profiles
│       │   │   ├── problems/
│       │   │   │   ├── [userId]/   # View user's problems
│       │   │   │   └── workspace/[problemId]/  # Admin workspace
│       │   │   └── pdf-export.tsx  # Admin PDF export (per user)
│       │   ├── api/
│       │   │   ├── export/         # GET /api/export?userId=X
│       │   │   ├── run/            # POST /api/run
│       │   │   └── upload/         # POST /api/upload
│       │   └── actions/
│       │       ├── auth.ts         # Admin login/logout
│       │       └── problems.ts     # Admin CRUD + test case persistence
│       └── lib/
│           └── prisma.ts
│
└── README.md                       # ← You are here
```

<br/>

## 🚀 Getting Started

### Prerequisites

| Tool | Version |
|------|---------|
| **Node.js** | `v18+` |
| **npm / yarn / pnpm** | latest |

### 1️⃣ Install Dependencies

```bash
# From root
cd user-app && npm install
cd ../admin-app && npm install
```

### 2️⃣ Initialize Database

```bash
cd user-app
npx prisma db push
npx prisma generate

cd ../admin-app
npx prisma generate
```

### 3️⃣ Configure Environment

Create `.env` in `user-app/`:
```env
DATABASE_URL="file:./dev.db"
EMAIL_USER="your-email@gmail.com"
EMAIL_PASS="your-app-password"
```

<br/>

## 🎯 Key Features

| Feature | Description |
|---------|-------------|
| 🧩 **Problem Management** | Create, edit, delete DSA problems with difficulty tags |
| 📝 **Structured Approaches** | Brute Force → Better → Optimal with time/space complexity |
| 💻 **Code Runner** | Execute code in Java, Python, C++, C, JS, Kotlin |
| 🧪 **Test Cases** | Add input/expected pairs, run all, see pass/fail |
| 🎨 **Syntax Highlighting** | Live colorized code in editor and PDF |
| 📄 **PDF Export** | Generate premium study decks with diagrams and code |
| 🔐 **OTP Authentication** | Email-based OTP login for users |
| 👑 **Admin Panel** | Full user and workspace oversight |

<br/>

---

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=14&duration=4000&pause=2000&color=6366F1&center=true&vCenter=true&width=400&lines=Built+with+%E2%9D%A4%EF%B8%8F+by+Rythm" alt="Footer" />
</div>