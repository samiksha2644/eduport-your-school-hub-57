# EduPort | School Communication & Academic Support Platform

<p align="center">
  <img src="public/favicon.png" alt="EduPort Logo" width="100" />
</p>

<h3 align="center">Bridging the Gap Between Schools, Students & Parents Through Technology</h3>

<p align="center">
  A centralized, bilingual digital platform designed to enhance school communication, academic accessibility, and student career development.
</p>

## Tech Stack

<p align="center">
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/>
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</p>

---

## Live Project

**EduPort** is a web-based school platform developed for an educational institution serving students from Class 5th to Class 12th.

The platform brings school announcements, academic resources, examination guidance, career counselling, and school-related information together in one accessible digital environment.

Unlike traditional static school websites, EduPort provides a dedicated administrator dashboard through which authorized school staff can manage website content dynamically without modifying the source code.

| Project Details | Description |
|---|---|
| Project Name | EduPort |
| Domain | Educational Technology (EdTech) |
| Target Audience | Students, Parents, Teachers & School Administration |
| Academic Range | Class 5th–12th |
| Interface | English & Marathi |
| Database | PostgreSQL |
| Backend Services | Supabase |
| Deployment | Vercel |
| Project Status | Deployed – Testing Phase |
| Estimated User Base | 2,000 users |

**Live Website:** [Visit EduPort]((https://eduport-your-school-hub-57-vbg8.vercel.app/))

---

## Table of Contents

- [Problem Statement](#-problem-statement)
- [Project Objectives](#-project-objectives)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Application Workflow](#-application-workflow)
- [Technology Stack](#-technology-stack)
- [Database & Storage Architecture](#-database--storage-architecture)
- [Security & Access Control](#-security--access-control)
- [SDG Alignment](#-sdg-alignment)
- [Installation & Setup](#-installation--setup)
- [Challenges & Solutions](#-challenges--solutions)
- [Future Enhancements](#-future-enhancements)

---

## Problem Statement

Traditional school communication often relies on physical notices, printed circulars, messaging applications, and fragmented information channels.

This creates several challenges:

- Parents may miss important school announcements.
- Students may struggle to find reliable academic resources.
- Career and entrance examination information is scattered across multiple platforms.
- School administrators depend on technical assistance for website updates.
- Regional-language accessibility is often limited.

EduPort addresses these challenges by providing a centralized, accessible, and administrator-managed educational platform.

## Project Objectives

1. Establish a centralized communication channel between the school and its stakeholders.
2. Improve access to academic resources and examination information.
3. Provide structured career guidance for students after Class 10th and 12th.
4. Enable administrators to manage website content independently.
5. Improve accessibility through English and Marathi language support.
6. Promote digital learning and contribute towards Quality Education.

---

## Key Features

### 1. Dynamic Homepage

- School banner and introduction.
- Vision and Mission.
- Scrolling announcement and notice bar.
- Centralized announcements section.
- Spotlight news for Class 10th and 12th students.
- School achievements and event highlights.
- Principal's Desk.
- Quick navigation to other sections.

### 2. Admin Dashboard

A centralized content management interface that allows authorized administrators to:

- Create, edit, and delete announcements.
- Manage homepage banners and spotlight news.
- Upload and manage gallery photographs.
- Update examination and scholarship information.
- Manage learning resources.
- Edit career guidance content.
- Add Marathi YouTube video recommendations.
- Update contact information and school location.

### 3. Digital Gallery

- Displays photographs of school events and activities.
- Supports direct image uploads from the administrator's device.
- Uses cloud storage for image management.
- Dynamically displays uploaded photographs.

### 4. Examination & Scholarship Guidance

Dedicated sections for:

- Scholarship Examination
- National Means-cum-Merit Scholarship (NMMS)

Each section includes:

- Examination overview.
- Eligibility criteria.
- Examination pattern.
- MAT (Mental Ability Test).
- SAT (Scholastic Aptitude Test).
- Syllabus.
- Learning resources and reference links.

### 5. Learning Resource Hub

- Centralized repository for academic resources.
- PDF-based study material uploads.
- Class-wise and subject-wise filtering.
- Scholarship and NMMS preparation materials.

### 6. Career Guidance

Structured career information for students after Class 10th and Class 12th.

**After Class 10th**
- Science
- Commerce
- Arts

**After Class 12th**
- Engineering – JEE
- Medical – NEET
- BSc / Research
- Commerce – CA, CS, CMA, BBA, BCom
- Arts – Law, Journalism, Psychology

**Additional Features**
- Entrance examination information: JEE, NEET, MHT-CET, CLAT and NDA.
- Career descriptions and opportunities.
- Marathi YouTube video recommendations.
- Interactive career guidance quizzes.
- Administrator-managed career information.

### 7. Bilingual Interface

- English and Marathi language support.
- Easy language switching.
- Regional-language accessibility for parents and students.

### 8. Contact & School Information

- Contact and feedback form.
- School phone number and email.
- School address.
- Embedded Google Maps location.
- Administrator-editable contact information.

---

## System Architecture

EduPort follows a client-server architecture with a React-based presentation layer and Supabase-powered backend services.

### High-Level Architecture

```mermaid
flowchart TB
    subgraph USERS["Application Users"]
        A["School Administrator"]
        B["Students"]
        C["Parents"]
        D["Teachers"]
    end

    subgraph FRONTEND["Presentation Layer"]
        E["React.js Application"]
        F["Public Website"]
        G["Admin Dashboard"]
        H["Bilingual Interface"]
    end

    subgraph BACKEND["Backend Services - Supabase"]
        I["Supabase Authentication"]
        J["PostgreSQL Database"]
        K["Supabase Storage"]
        L["Row Level Security"]
    end

    subgraph DEPLOYMENT["Deployment"]
        M["Vercel Hosting"]
    end

    A --> G
    B --> F
    C --> F
    D --> F

    F --> E
    G --> E
    H --> E

    E --> I
    E --> J
    E --> K

    I --> L
    J --> L
    K --> L

    M --> E
```

### Architecture Components

| Layer | Technology | Responsibility |
|---|---|---|
| Presentation | React.js | User interface and dynamic rendering |
| Authentication | Supabase Auth | Administrator authentication |
| Database | PostgreSQL | Structured application data |
| Cloud Storage | Supabase Storage | Images and PDF documents |
| Security | Supabase RLS | Database access restrictions |
| Hosting | Vercel | Application deployment |

---

## Application Workflow

### Admin Content Management Workflow

The admin dashboard follows a centralized content management approach.

```mermaid
flowchart TD
    A["Admin Login"] --> B["Authentication Verification"]
    B --> C{"Authorized Admin?"}

    C -->|No| D["Access Denied"]
    C -->|Yes| E["Admin Dashboard"]

    E --> F["Select Content Module"]

    F --> G["Announcements"]
    F --> H["Gallery"]
    F --> I["Career Guidance"]
    F --> J["Learning Resources"]
    F --> K["School Settings"]

    G --> L["Create / Edit / Delete"]
    H --> M["Upload Image"]
    I --> L
    J --> N["Upload PDF"]
    K --> L

    L --> O["Supabase Database"]
    M --> P["Supabase Storage"]
    N --> P

    P --> O
    O --> Q["Frontend Fetches Updated Content"]
    Q --> R["Changes Visible on Website"]
```

### Public User Workflow

```mermaid
flowchart TD
    A["User Opens EduPort"] --> B["React Application Loads"]
    B --> C["Select Language"]

    C --> D["Fetch Public Content"]
    D --> E["Supabase Database"]

    E --> F["Homepage"]
    F --> G["Announcements"]
    F --> H["Gallery"]
    F --> I["Learning Resources"]
    F --> J["Career Guidance"]
    F --> K["Examination Information"]

    G --> L["Display Updated Information"]
    H --> L
    I --> L
    J --> L
    K --> L
```

---

## Technology Stack

| Technology | Usage |
|---|---|
| React.js | Component-based frontend development |
| JavaScript | Application logic |
| Supabase | Backend-as-a-Service |
| PostgreSQL | Relational database |
| Supabase Auth | Authentication |
| Supabase Storage | File and image storage |
| Supabase RLS | Database-level access control |
| CSS / Tailwind CSS | Styling and responsive UI |
| Git & GitHub | Version control |
| Lovable AI | AI-assisted development |
| Cursor | Code editing and debugging |
| Vercel | Deployment and hosting |

*Note: Supabase provides the backend services used by this application. Node.js and Express.js are not claimed as separate implemented backend technologies.*

---

## Database & Storage Architecture

EduPort uses PostgreSQL through Supabase for structured and persistent data storage.

The application separates structured information from uploaded media.

```mermaid
flowchart TD
    A["EduPort Application"] --> B["Supabase"]

    B --> C["PostgreSQL Database"]
    B --> D["Supabase Storage"]

    C --> E["Announcements"]
    C --> F["Gallery Metadata"]
    C --> G["Career Guidance"]
    C --> H["Examination Content"]
    C --> I["Learning Resources Metadata"]
    C --> J["Contact & Settings"]
    C --> K["Authentication & User Data"]

    D --> L["Gallery Images"]
    D --> M["Learning Resource PDFs"]
    D --> N["Website Images"]

    G -. "Video URLs" .-> O["YouTube"]
```

**Database Responsibilities**

- Store structured website content.
- Maintain administrator and authentication information.
- Store references to uploaded files.
- Support dynamic content retrieval.
- Preserve updates across devices and sessions.

**Storage Responsibilities**

- Store gallery photographs.
- Store uploaded PDF documents.
- Store other application media.

---

## Security & Access Control

EduPort follows an administrator-controlled content management model.

**Public Users**
- View announcements and achievements.
- Access gallery images.
- Browse academic resources.
- Read career guidance information.
- Access school contact information.

**Administrator**
- Access the protected admin dashboard.
- Manage website content.
- Upload and delete media.
- Modify school information.

### Security Mechanisms

- Supabase Authentication for identity verification.
- Row Level Security (RLS) for database-level permissions.
- Public read access only for intended public content.
- Restricted administrative write operations.
- Environment variables for application configuration.

---

## SDG Alignment – Quality Education

EduPort contributes to **United Nations Sustainable Development Goal 4 (SDG 4): Quality Education**.

| SDG Objective | EduPort Contribution |
|---|---|
| Educational Accessibility | Centralized access to learning materials |
| Digital Learning | Online study resources and examination preparation |
| Career Awareness | Structured career guidance |
| Equal Access to Information | English and Marathi interfaces |
| Educational Opportunities | Scholarship information and resources |

The platform aims to make educational information more accessible and strengthen the digital connection between schools, students, and parents.

---

## Installation & Setup

Follow these steps to run EduPort locally.

### Prerequisites

- Node.js
- npm
- Git
- Supabase project credentials

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project

```bash
cd eduport
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the project root.

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_publishable_or_anon_key
```

Use the appropriate public Supabase key for your project. Never expose the service-role key in frontend code.

### 5. Start the Development Server

```bash
npm run dev
```

The application will run at the local URL displayed in the terminal.

---

## Challenges & Solutions

Developing EduPort involved solving several practical full-stack development challenges.

| Challenge | Solution / Learning |
|---|---|
| Authentication inconsistencies | Debugged Supabase authentication and session handling |
| RLS policy errors | Reviewed and corrected database and storage access policies |
| Image and PDF upload failures | Configured cloud storage and associated database records |
| Admin changes disappearing | Migrated editable content to persistent cloud storage |
| Cross-device synchronization | Used centralized database storage instead of browser-local data |
| Content not updating immediately | Improved frontend data fetching and state refresh |
| Vercel routing errors | Investigated SPA fallback and deployment configuration |
| Default branding | Customized favicon and website assets |

These challenges provided practical experience in cloud integration, database security, authentication, debugging, deployment, and application architecture.

---

## Future Enhancements

Potential improvements for future versions include:

- Dedicated student and parent accounts.
- Attendance and academic performance tracking.
- Online fee management.
- Push notifications for important announcements.
- Advanced academic calendar and school diary.
- AI-powered educational assistant.
- Personalized learning recommendations.
- Student performance analytics.

---

## Project Impact

- Developed for a school serving students from Class 5th to Class 12th.
- Designed to support an estimated user base of approximately 2,000.
- Provides bilingual access to educational information.
- Enables non-technical school staff to manage website content independently.
- Centralizes academic resources, career guidance, and school announcements.
- Deployed and undergoing testing before regular school use.

---

## Screenshots

Add screenshots of the actual deployed application here.

| Homepage | Admin Dashboard |
|---|---|
| Add homepage screenshot | Add admin dashboard screenshot |

| Career Guidance | Learning Resource Hub |
|---|---|
| Add career guidance screenshot | Add learning resources screenshot |

---

## Acknowledgements & Resources

- [React Documentation](https://react.dev/)
- [Supabase Documentation](https://supabase.com/docs)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Vercel Documentation](https://vercel.com/docs)
- [GitHub Documentation](https://docs.github.com/)

---

<p align="center">
  <strong>EduPort – Making Education More Accessible, Connected & Digital.</strong>
</p>

<p align="center">
  Built with a vision to support Quality Education through technology.
</p>
