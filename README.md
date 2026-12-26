<a href="https://chestermpalad-dev.vercel.app/">
  <img src="./profile-media/chester.svg" width="100%" alt="Chester Mikhail Palad — Full-stack developer in Sariaya, Philippines. Visit my portfolio." />
</a>

<p align="center">
  <a href="https://chestermpalad-dev.vercel.app/"><img src="./profile-media/portfolio.svg" alt="Portfolio" /></a>&nbsp;
  <a href="https://chestermpalad-dev.vercel.app/resume.html"><img src="./profile-media/resume.svg" alt="Résumé" /></a>&nbsp;
  <a href="https://www.linkedin.com/in/chestermpalad-dev/"><img src="./profile-media/linkedin.svg" alt="LinkedIn" /></a>&nbsp;
  <a href="mailto:chestermpalad@gmail.com"><img src="./profile-media/email.svg" alt="Email Chester" /></a>
</p>

Hi, I’m **Chester Mikhail Palad**, a fourth-year BS Information Technology student at **CSTC Sariaya** in the Philippines. I enjoy building web applications, solving problems, and learning how to make the systems I build more reliable.

I'm currently seeking a **remote software engineering internship (OJT) starting January 2027**, with an interest in full-stack and backend development.

[View my portfolio](https://chestermpalad-dev.vercel.app/) · [View my résumé](https://chestermpalad-dev.vercel.app/resume.html)

## Featured projects

<a href="https://thesyncsystem.online/">
  <img src="./profile-media/thesync.svg" width="100%" alt="TheSync — Research defense management system. Open the live app." />
</a>

[**TheSync**](https://thesyncsystem.online/) connects research manuscripts, defense recordings, and panel feedback to a revision checklist. Students can track their progress, and panelists can verify revisions against the manuscript and original feedback.

<details>
<summary><strong>Implementation details</strong></summary>

- Built separate dashboards and permissions for students, panelists, and chairpersons.
- Integrated Google Drive and AssemblyAI for manuscript access and speaker-aware transcription.
- Connected a Python service using spaCy and TF-IDF to extract key concepts for panel review.
- Deployed the Node.js and MySQL application on Ubuntu using PM2.

**Stack:** Node.js, Express.js, MySQL, Python, FastAPI, AssemblyAI, spaCy, TF-IDF.

</details>

[Live website](https://thesyncsystem.online/) · [Source code](https://github.com/chestermpalad-dev/TheSync)

<a href="https://bilynzo.vercel.app/">
  <img src="./profile-media/bilynzo.svg" width="100%" alt="Bilynzo — E-commerce marketplace with desktop and mobile previews. Open the live app." />
</a>

[**Bilynzo**](https://bilynzo.vercel.app/) is a Philippine e-commerce marketplace with a responsive storefront, shopping cart, checkout, and tools for sellers to manage listings and orders.

<details>
<summary><strong>Implementation details</strong></summary>

- Built a Next.js storefront and connected Google sign-in through NextAuth.js.
- Validated order requests with Zod and stored listings and orders using libSQL.
- Added listing version checks during checkout to detect competing inventory changes.

**Stack:** Next.js, React, TypeScript, NextAuth.js, Google OAuth 2.0, Zod, SQLite/libSQL, Vercel.

</details>

[Live website](https://bilynzo.vercel.app/)

<a href="https://resolvenest-chestermpalad.vercel.app/">
  <img src="./profile-media/resolvenest.svg" width="100%" alt="ResolveNest — Customer support inbox. Open the live app." />
</a>

[**ResolveNest**](https://resolvenest-chestermpalad.vercel.app/) gives support teams a shared ticket queue, private notes, and an editor for AI-assisted replies. Agents can hand off a request with its conversation history and review suggested messages before sending them.

<details>
<summary><strong>Implementation details</strong></summary>

- Built the ticket queue, assignment workflow, and workspace permissions.
- Used PostgreSQL for tickets and conversation history.
- Implemented account protections including two-factor authentication.

**Stack:** JavaScript, Node.js, PostgreSQL, REST APIs, TOTP.

</details>

[Live website](https://resolvenest-chestermpalad.vercel.app/)

<a href="https://riches.chesterpalad-dev.workers.dev/">
  <img src="./profile-media/riches.svg" width="100%" alt="RiChes — Goal, calendar and budget planner with desktop and mobile previews. Open the live app." />
</a>

[**RiChes**](https://riches.chesterpalad-dev.workers.dev/) helps people organize goals, milestones, and expenses. Users can manage their own plans and invite a partner to a shared calendar.

<details>
<summary><strong>Implementation details</strong></summary>

- Built a React and TypeScript planner backed by Cloudflare Workers and D1.
- Integrated Google sign-in and separated personal records from shared calendar events.
- Added version checks to detect conflicting edits from different devices.

**Stack:** React, TypeScript, Vite, Cloudflare Workers, Cloudflare D1, Google OAuth 2.0, Zod.

</details>

[Live website](https://riches.chesterpalad-dev.workers.dev/)

<a href="https://veylnook.vercel.app/">
  <img src="./profile-media/veylnook.svg" width="100%" alt="Veylnook — Bookmark manager with desktop and mobile previews. Open the live app." />
</a>

[**Veylnook**](https://veylnook.vercel.app/) is a bookmark library for saving useful links, organizing collections, and finding references by title, tag, or favorite status.

<details>
<summary><strong>Implementation details</strong></summary>

- Built a responsive React interface with Tailwind CSS and Supabase Auth.
- Stored bookmarks in PostgreSQL with row-level security to restrict access to each user’s own links.
- Used a per-account uniqueness constraint to prevent duplicate bookmarks.

**Stack:** React, JavaScript, Tailwind CSS, Vite, Supabase Auth, PostgreSQL, Vercel.

</details>

[Live website](https://veylnook.vercel.app/)

## Front-end prototypes

I designed and coded these four responsive sites to practice ordering and booking workflows. Select a preview to try the prototype.

<p align="center">
  <a href="https://chestermpalad-dev.vercel.app/prototypes/pala/"><img src="./profile-media/pala.svg" width="49%" alt="Pala Pizza — food ordering" /></a>
  <a href="https://chestermpalad-dev.vercel.app/prototypes/isla/"><img src="./profile-media/isla.svg" width="49%" alt="Isla Amihan — resort reservations" /></a>
  <a href="https://chestermpalad-dev.vercel.app/prototypes/hubog/"><img src="./profile-media/hubog.svg" width="49%" alt="Hubog — furniture store" /></a>
  <a href="https://chestermpalad-dev.vercel.app/prototypes/kanto/"><img src="./profile-media/kanto.svg" width="49%" alt="Kanto Barber Club — appointment booking" /></a>
</p>

## Tech stack

| Area | Technologies |
| :--- | :--- |
| Front end | HTML5, CSS3, JavaScript, TypeScript, React, Next.js, Tailwind CSS, Vite |
| Back end | Node.js, Express.js, Python, FastAPI, REST APIs, Cloudflare Workers |
| Databases | SQL, MySQL, PostgreSQL, MariaDB, Supabase, SQLite, libSQL, Cloudflare D1 |
| Authentication & security | JWT, NextAuth.js, Google OAuth 2.0, role-based access control (RBAC), two-factor authentication |
| AI & NLP | AssemblyAI, OpenAI API, spaCy, TF-IDF |
| Cloud & DevOps | Vercel, AWS, Docker, Linux, GitHub Actions, PM2 |
| Tools & integrations | Git, GitHub, Figma, Google APIs, WebSockets, Zod |

I’m continuing to learn about application security, cloud deployment, and maintainable API design.

## Certification projects

- [**freeCodeCamp — Back-End Development and APIs**](https://github.com/chestermpalad-dev/freecodecamp-backend-projects) — Node.js and server-side API exercises.
- [**freeCodeCamp — Relational Database**](https://github.com/chestermpalad-dev/freecodecamp-relational-database-projects) — PostgreSQL, SQL, Bash, and Git projects.

<details>
<summary><strong>Education and certifications</strong></summary>

**BS in Information Technology** · CSTC Sariaya · Expected 2027

**freeCodeCamp**

- Responsive Web Design
- JavaScript
- Front-End Development Libraries
- Python
- Relational Database
- Back-End Development and APIs

**HackerRank**

- Software Engineer
- Frontend Developer (React)
- SQL (Advanced)
- REST API (Intermediate)

[View my full certificate gallery](https://chestermpalad-dev.vercel.app/#certifications)

</details>

---

I'm interested in internship opportunities and collaborating with other developers.

[Portfolio](https://chestermpalad-dev.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/chestermpalad-dev/) · [Email](mailto:chestermpalad@gmail.com)
