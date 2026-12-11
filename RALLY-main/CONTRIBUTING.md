# Contributing to RALLY 🏆

Thanks for your interest in **RALLY — Sports Club Management System**! RALLY is a centralized platform for sports clubs to manage members, training schedules, events, and communication. It was built for the SEE hackathon at REVA University, and contributions of all sizes are welcome — bug fixes, new features, documentation, or design improvements.

- 🌐 Live demo: https://rally-sports-club.vercel.app

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer (with npm)
- Git

### Setup

```bash
git clone https://github.com/<your-username>/RALLY.git
cd RALLY
npm install
npm run dev
```

Then open the local URL Vite prints (usually http://localhost:5173).

Other scripts:

```bash
npm run build    # production build into dist/
npm run preview  # preview the production build locally
```

### Demo Accounts

Use these seeded accounts to explore every role — no sign-up needed:

| Role   | Email             | Password  |
|--------|-------------------|-----------|
| Member | member@rally.club | member123 |
| Coach  | coach@rally.club  | coach123  |
| Admin  | admin@rally.club  | admin123  |
| Owner  | owner@rally.club  | owner123  |

### Demo Data & Supabase Fallback

RALLY ships with seeded demo data, so it works out of the box with **no backend setup**.

When Supabase environment variables are configured (`VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in a local `.env` file), the app syncs its state to Supabase (PostgreSQL, accessed through Supabase's inbuilt REST API). If those variables are missing or Supabase is unreachable, the app automatically falls back to local storage with the seeded demo data, so you can develop and test everything offline.

> ⚠️ Never commit a real `.env` file or any secret keys. The demo accounts above are public sample credentials for the seeded data only. Don't reuse those passwords anywhere else.

A couple of things to note:

- **WhatsApp / Gmail alerts** are pre-filled messages that open in WhatsApp or Gmail for the user to tap and send. RALLY does not send messages automatically in the background.
- **AI Insights** are rule-based analytics over attendance and engagement data (for example, flagging members whose attendance is dropping), not a trained machine-learning model.

## Project Structure

```text
RALLY/
├── index.html
├── vite.config.js
├── package.json
├── public/
│   └── favicon.svg
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── styles.css
    ├── components/
    │   ├── Layout.jsx
    │   ├── cards.jsx
    │   ├── forms.jsx
    │   ├── sections.jsx
    │   └── ui.jsx
    ├── lib/
    │   ├── seed.js
    │   ├── store.jsx
    │   ├── supabase.js
    │   └── password.js
    └── pages/
        ├── Landing.jsx
        ├── Auth.jsx
        ├── Dashboard.jsx
        ├── Members.jsx
        ├── Coaches.jsx
        ├── Schedule.jsx
        ├── Events.jsx
        ├── Announcements.jsx
        ├── Membership.jsx
        ├── Reviews.jsx
        ├── Contact.jsx
        ├── Profile.jsx
        └── Admin.jsx
```

**Tech stack:** React + Vite (frontend), Supabase PostgreSQL with its inbuilt REST API (backend), deployed on Vercel.

## How to Contribute

1. **Fork** the repository on GitHub.
2. **Clone** your fork and create a branch for your change:

   ```bash
   git clone https://github.com/<your-username>/RALLY.git
   cd RALLY
   git checkout -b feature/short-description
   ```

   Use a clear branch name, e.g. `fix/attendance-count`, `feature/event-reminders`, or `docs/readme-screenshots`.

3. **Make your change.** Keep it focused — one feature or fix per pull request is easier to review.
4. **Test it locally** with `npm run dev`. Log in with the demo accounts and check the roles your change touches. Also run `npm run build` to make sure the production build passes.
5. **Commit** with a clear message, e.g. `fix: correct attendance percentage when no sessions yet`.
6. **Push** your branch and open a Pull Request against `main`, describing:
   - What you changed and why.
   - How you tested it.
   - Screenshots or a short clip for any UI changes.
7. Respond to review feedback. Small follow-up commits on the same branch are fine.

Found a bug but not sure how to fix it? Opening an issue with steps to reproduce, the role you were logged in as, and a screenshot is a great contribution too.

## Good First Issues

New here? These are some areas where you can contribute:

- 📱 Improve responsive layout on small phones.
- ♿ Improve accessibility on forms, including labels, focus states, and keyboard navigation.
- 🌙 Improve dark-mode styling or add a theme toggle.
- 🔍 Add search or filters to the Members or Events page.
- 📊 Add new AI Insights rules.
- 🏅 Add event RSVP counts or a waitlist when an event is full.
- 📅 Export the training schedule as a calendar (.ics) file.
- 🧪 Add unit tests for helpers in `src/lib/`.
- 📝 Improve documentation with screenshots or a feature walkthrough.
- 🌐 Add Kannada/Hindi translations for key UI strings.

## Code Style

- Use **React function components** with hooks.
- Use **plain JavaScript / JSX** (no TypeScript in this project).
- Follow the existing code style and formatting.
- Put reusable UI in `src/components/`, page-level screens in `src/pages/`, and shared logic/data in `src/lib/`.
- Keep styling in `src/styles.css` using the existing class naming approach.
- Name variables and functions clearly.
- Avoid adding new dependencies for tasks that can be handled with existing code.
- Keep demo data believable and internally consistent.
- Never hard-code real personal phone numbers or email addresses. Contact actions should use the club's configured contact details.

## Questions?

Open a GitHub issue if you have questions or run into problems.

If RALLY helps your club, a ⭐ on the repository means a lot. Happy contributing!
