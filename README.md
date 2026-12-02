# Eduport ~Learn, Share, Track, Grow
# School Management & Academic Support Platform

\<p align="center">   \<strong>Bridging the Gap Between Schools, Students & Parents Through Technology\</strong> \</p>

EduPort is a bilingual (English and Marathi) web-based educational platform developed for a school catering to students from **Class 5th to Class 12th**.

The platform aims to centralize school communication, academic information, learning resources, and career guidance under one digital platform. It provides an easy-to-use interface for students, parents, and teachers, along with a dedicated admin dashboard that enables school administrators to manage website content without modifying the source code.

**Project Status:** Deployed | Currently in Testing Phase
**Expected User Base:** Approximately 2,000 users

---

## Key Features

### 1. Dynamic Homepage

- School introduction with a prominent banner image.
- Vision and Mission section.
- Announcements and scrolling notice bar.
- Achievements and school event highlights.
- Spotlight section for important updates for Class 10th and 12th students.
- Principal's Desk.
- Contact and feedback section.

### 2. Admin Dashboard

- Dedicated admin authentication.
- Centralized content management.
- Add, edit, and delete announcements and achievements.
- Manage homepage banners and spotlight news.
- Upload gallery images directly from the device.
- Manage career guidance and examination content.
- Update school contact information and Google Maps location.

### 3. Gallery

- Displays photographs of recent school events and activities.
- Supports image uploads through the admin dashboard.
- Dynamically displays updated gallery content.

### 4. Examination & Scholarship Guidance

Dedicated sections for:

- Scholarship Examination
- National Means-cum-Merit Scholarship (NMMS)

Includes:

- Examination overview.
- Eligibility criteria.
- Examination pattern (MAT and SAT).
- Syllabus information.
- Previous-year question papers and study resources.

### 5. Learning Resource Hub

- Centralized educational resource repository.
- PDF-based study material uploads.
- Class and subject-based filtering.
- Resources for scholarship and NMMS examinations.

### 6. Career Guidance

Structured career guidance for students after Class 10th and Class 12th.

**After 10th:**

- Science
- Commerce
- Arts

**After 12th:**

- Engineering (JEE)
- Medical (NEET)
- BSc / Research
- Commerce-related careers
- Arts-related careers

Additional features:

- Entrance examination information (JEE, NEET, MHT-CET, CLAT, NDA).
- Career descriptions and opportunities.
- Marathi YouTube video recommendations.
- Interactive career guidance quizzes.
- Admin-managed career content.

### 7. Bilingual Interface

- English and Marathi language support.
- Easy language switching.
- Designed to improve accessibility for regional-language users.

### 8. Contact & Location

- Contact and feedback form.
- Editable school phone number, email, and address.
- Embedded Google Maps location in the footer.

---

## Technology Stack

| Technology         | Purpose                             |
| ------------------ | ----------------------------------- |
| React.js           | Frontend development                |
| Supabase           | Backend services and database       |
| PostgreSQL         | Relational database                 |
| Supabase Auth      | Admin authentication                |
| Supabase Storage   | Image and PDF storage               |
| Tailwind CSS / CSS | UI styling                          |
| Lovable AI         | AI-assisted application development |
| Cursor             | Code editing and debugging          |
| Git & GitHub       | Version control                     |
| Vercel             | Website deployment                  |

*Note: The backend uses Supabase services. Node.js and Express.js are not listed as implemented technologies unless a separate Express backend is actually present in the repository.*

---

## System Architecture

EduPort follows a client-server architecture with a centralized cloud backend.

**Application Workflow:**

1. The administrator authenticates through the admin login.
2. The admin dashboard allows authorized content modifications.
3. Changes are stored in the Supabase PostgreSQL database.
4. Images and PDF documents are stored using Supabase Storage.
5. The React frontend retrieves the latest content.
6. Students, parents, and teachers access the updated information through the website.

This architecture enables centralized content management and access across multiple devices.

---

## Societal Impact – UN Sustainable Development Goal 4

EduPort aligns with **SDG 4: Quality Education**.

The platform contributes towards:

- Improving access to educational resources.
- Promoting digital learning.
- Providing structured career guidance.
- Increasing awareness of scholarship opportunities.
- Making educational information accessible in Marathi and English.
- Strengthening communication between schools and parents.

---

## Installation & Local Setup

Follow these steps to run EduPort locally.

**1. Clone the repository**

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

**2. Navigate to the project directory**

```bash
cd eduport
```

**3. Install dependencies**

```bash
npm install
```

**4. Configure environment variables**

Create a `.env` file in the project root:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Use the appropriate public Supabase key configured for your project. Never expose a Supabase service-role key in frontend code.

**5. Start the development server**

```bash
npm run dev
```

The application will be available at the local development URL displayed in your terminal.

---

## Challenges & Technical Learnings

During development, several real-world technical challenges were encountered and addressed:

- Configuring admin authentication and access control.
- Resolving Supabase Row Level Security (RLS) policy errors.
- Implementing image and PDF uploads through cloud storage.
- Fixing data persistence issues caused by browser-based local storage.
- Ensuring synchronization of data across multiple devices.
- Resolving dynamic content rendering and database update issues.
- Troubleshooting deployment and client-side routing issues on Vercel.
- Customizing application branding and favicon.

The project provided practical exposure to full-stack application development, cloud database management, authentication, debugging, deployment, and AI-assisted software development.

---

## Future Scope

Potential enhancements include:

- Dedicated student and parent accounts.
- Attendance tracking and academic performance monitoring.
- Online fee management.
- Push notifications for important announcements.
- Advanced academic calendar and school diary.
- AI-powered educational assistant.
- Student progress analytics.

---

## Project Impact

- Developed for a school serving students from Class 5th to Class 12th.
- Designed to support approximately 2,000 students, parents, and school staff.
- Provides bilingual educational accessibility.
- Enables non-technical administrators to manage website content independently.
- Currently deployed and undergoing testing before regular school usage.

---

## Acknowledgements

- [React Documentation](https://react.dev/)
- [Supabase Documentation](https://supabase.com/docs)
- [Vercel Documentation](https://vercel.com/docs)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)

---

**EduPort – Making Education More Accessible, Connected & Digital.**
