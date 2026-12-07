# CareHive Project Overview

CareHive is a health and wellness platform built with Next.js 15, React 19, MongoDB, Firebase Authentication, Stripe, and Google Gemini AI. It serves three user roles: **admin**, **doctor**, and **user** (patient). The platform uses three MongoDB databases: `carehive`, `healthDB`, `gymDB`, and `fitness`.

Below is a numbered list of every feature that exists in the project, organized by module. Each feature is described in 1–3 short sentences.

---

## 1. Authentication and User Accounts

1. **User login**: Users can log in with email and password using Firebase Authentication. Social login and a forgot-password option are available on the login page (`/login`).
2. **User registration**: New users can create an account through the signup page (`/signup`) using Firebase Authentication.
3. **User profile**: Users can view and edit their personal profile on the profile page (`/profile`).
4. **Role-based access**: Every user has a role stored in the MongoDB `users` collection: `admin`, `doctor`, or `user`. The dashboard redirects users to the correct role-based dashboard after login.
5. **Authentication context**: Login state and user details are managed through `authContext.jsx`, `authProvider.jsx`, `UserContext.jsx`, and the `UseAuth` hook.

---

## 2. User (Patient/Customer) Features

### Dashboard and Health Tracking
1. **User dashboard**: The user dashboard (`/dashboard/user`) shows an overview of the user's health data and quick access to features.
2. **Health stats**: Users can view and update their health statistics such as BMI, calories, and activity metrics at `/dashboard/user/health-stats`. Data is stored in the `healthMetrics` collection and served by `/api/get-health-stats/[userId]` (GET, POST, PUT).
3. **BMI Calculator**: A BMI calculator component (`BmiCalculator.jsx`) lets users calculate body mass index from weight and height.
4. **Calorie tracking**: Users can log daily meals with food name, calories, carbs, protein, fat, and portion size via `/api/calories` (GET today's meals, POST add a meal).
5. **Health log AI recommendations**: Users can get AI-generated diet, workout, and sleep recommendations based on BMI and calorie data through `/api/healthlog` (POST, powered by Gemini AI).
6. **To-do tasks**: Users can create, mark complete, and delete personal to-do tasks via `/api/get-todo-task/[userId]` (GET, POST, PATCH, DELETE).
7. **Health goals**: Users can add, update progress on, and delete personal health goals via `/api/user-goal/[userId]` (GET, PATCH, DELETE).
8. **Progress tracking**: Users can record fitness progress (age, weight, gym time, yoga time, mental state) via `/api/progress` (GET, POST, PUT).
9. **Medication reminder**: Users can add, view, and delete medicine reminders with name, days, time, and pill count via `/api/medicine-remainder` (PATCH add, GET list, DELETE).

### Appointments
10. **Book doctor appointment**: Users can book an appointment with a doctor and pay through Stripe. Payment completion is handled by the Stripe webhook (`/api/stripe-webhook`), which saves the appointment to the `userAppointments` collection and reduces the doctor's available slot count.
11. **View my appointments**: Users can view their appointment list at `/dashboard/user/appointments`, served by `/api/get-appointment-list/[userId]` (GET).
12. **Appointment details**: A specific appointment can be fetched by user ID and session ID via `/api/appointments` (GET).

### AI and Reports
13. **Medical report analyzer**: Users can upload a medical report (PDF, JPG, or PNG, max 10 MB) and receive AI analysis from Gemini 2.0 Flash at `/api/reprtanalyzer-ai` (POST). Follow-up questions with conversation history are supported.
14. **eHealth report**: Users can save and view eHealth reports with patient name, image link, and email via `/api/ehealth-report` (GET by user, POST create) and `/api/ehealth-report/all` (GET all). Reports can be deleted via `/api/ehealth-report/[id]` (DELETE).

### Donations
15. **Blood donation**: Users can register as a blood donor and view all blood donors via `/api/blood-donation` (GET, POST, PATCH, DELETE).
16. **Organ donation**: Users can register as an organ donor and view all organ donors via `/api/organ-donation` (GET, POST, PATCH, DELETE).

### Communication
17. **Chat with doctor**: Users can chat with doctors through the doctor-chat page (`/dashboard/user/doctor-chat`) and the messages API (`/api/messages`, GET and POST).

### Wellness and Fitness
18. **Wellness check-in**: A daily wellness check-in and mood-based health feature is available on the wellness page (`/wellness`).
19. **Recipe of the day**: Users can view recipes via `/api/RecipeOfTheDay` (GET) and the RecipeOfTheDay page (`/RecipeOfTheDay`).

---

## 3. Doctor Features

### Profile and Availability
1. **Doctor application**: Users can apply to become a doctor through the apply-for-doctor page (`/apply-for-doctor`). Applications are submitted to `/api/approved-doctor` (POST) and stored in the `doctors` collection as unverified requests.
2. **Doctor availability schedule**: Doctors can set and manage their working hours, patient limits per day, total capacity, and meet link via `/api/doctors-slots/[id]` (GET, PATCH, DELETE). This is reached from the dashboard Availability page.
3. **Single doctor lookup**: A doctor's profile can be fetched by email via `/api/singleDoctor/[id]` (GET).

### Appointments and Patients
4. **Doctor appointments**: Doctors can view all their appointments with statistics (total count and breakdown by meeting type) via `/api/doctor-appointments/[docId]` (GET), reached from `/dashboard/doctor/[doctorId]/appointments`.
5. **Doctor patients**: Doctors can view their patients with pagination and search (by patient name, email, or user ID) via `/api/doctor-patients/[docId]` (GET), reached from `/dashboard/doctor/[doctorId]/patients`.
6. **Update appointment status**: Doctors can update an appointment status (upcoming, in-progress, completed, cancelled) via `/api/doc-appointments-status/[userId]/[serialNo]` (PUT).

### Social and Communication
7. **Create doctor post**: Doctors can create social posts/blogs through the doctors-social-post page (`/dashboard/doctor/doctors-social-post`).
8. **Chat with users**: Doctors can message users via `/dashboard/doctor/messages` and the `/api/messages` API (GET, POST).
9. **Doctor reports**: Doctors can access reports through the reports page (`/dashboard/doctor/reports`).

### Dashboard
10. **Doctor dashboard overview**: The doctor dashboard (`/dashboard/doctor`) shows stats, schedule, and performance components (`DashboardStats`, `DoctorsSchedule`, `PerformanceAndActions`).

---

## 4. Admin Features

### User Management
1. **View all users**: Admins can list all users with their name, email, and role via `/api/users` (GET). A single user can be fetched by email using the same endpoint.
2. **Create user**: Admins can create a new user via `/api/users` (POST).
3. **Update user**: Admins can update a user's name, email, or role via `/api/users` (PUT).
4. **Delete user**: Admins can delete a user via `/api/users` (DELETE).
5. **Admin dashboard overview**: The admin dashboard (`/dashboard/admin`) shows user statistics (total users, admins, regular users, active users), a user distribution pie chart, a weekly activity bar chart, and a paginated user management table with edit and delete actions. Data is exported visually but the endpoint itself does not export files.

### Doctor Management
6. **View all doctors (admin)**: Admins can fetch all doctor applications (verified and unverified) via `/api/doctors-admin-fetch` (GET).
7. **Update doctor verification (admin)**: Admins can verify or unverify a doctor and update their role accordingly via `/api/doctors-admin-fetch/[id]` (PATCH).
8. **Doctor approval workflow**: Admins can view pending doctor applications via `/api/approved-doctor` (GET), approve an application via `/api/approved-doctor/[id]/approve` (POST — sets `isVerified: true` and changes the user role to `doctor`), and reject an application with remarks via `/api/approved-doctor/[id]/reject` (POST).
9. **Pending approvals monitor**: The `usePendingDoctorApprovals` hook polls the approved-doctor API every 30 seconds to show admins the count of pending doctor requests.

### Content Management
10. **Add gym plans**: Admins can create gym plans via the add-gym-plans page (`/dashboard/admin/add-gym-plans`). Gym plans support full CRUD via `/api/gym-plans` (GET, POST, PUT, DELETE) in the `gymDB` database.
11. **Add yoga technique**: Admins can create yoga techniques via the add-yoga-technique page (`/dashboard/admin/add-yoga-technique`). Yoga techniques support full CRUD via `/api/yoga-techniques` (GET, POST, PUT, DELETE) in the `fitness` database.
12. **Admin reports**: Admins can view reports through the reports page (`/dashboard/admin/reports`).

---

## 5. Blogs and Social Interaction

1. **Create blog**: Users or doctors can create a blog post with title, category, content, optional image, and author via `/api/blogs` (POST). New blogs are saved as drafts in the `healthDB` database.
2. **List blogs**: All blog posts can be fetched, sorted by newest first, via `/api/blogs` (GET).
3. **Blog interactions**: Users can like a blog, add a comment, update their own comment, or delete their own comment via `/api/blogs` (PATCH with `type` field: like, comment, update-comment, delete-comment).
4. **Update blog**: Blog content and image can be updated by ID via `/api/blogs` (PUT).
5. **Delete blog**: A blog can be deleted by ID via `/api/blogs` (DELETE).
6. **Summarize blog**: Blog content can be summarized using Gemini AI via `/api/summarize-blog` (POST).

---

## 6. Hospital Directory and Emergency (SOS)

1. **Hospital directory**: Users can browse hospitals with search by name, address, care type, or city, city filtering, and pagination (12 per page) via `/api/hospital-list` (GET). A city-based filter is also available via POST.
2. **SOS nearby hospitals**: In an emergency, users can send their latitude and longitude to `/api/sos` (POST), which uses the Haversine distance formula to find nearby hospitals (25 km radius in dense cities, 300 km in rural areas, max 20 results sorted by distance).
3. **Hospital details modal**: Hospital details can be viewed in a modal component (`HospitalDetailsModal.jsx`).

---

## 7. Payments and Subscriptions (Stripe)

1. **Appointment payment**: Users can pay for a doctor appointment through Stripe Checkout via `/api/payment` (POST), which creates a checkout session in BDT currency.
2. **Premium subscription payment**: Users can upgrade to a premium user through Stripe Checkout via `/api/subscription-payment` (POST).
3. **Stripe webhook**: The webhook at `/api/stripe-webhook` (POST) handles completed Stripe checkout sessions. If the payment type is `premium`, it activates the user's premium subscription (`isPremium: true`). If the payment type is `appointment`, it finalizes the booking, assigns a serial number, and decrements the doctor's slot capacity.
4. **Retrieve payment session**: A Stripe checkout session can be retrieved by session ID via `/api/payment-session/[id]` (GET).
5. **Check premium status**: A user's premium status can be checked via `/api/check-premium-user` (GET).
6. **Payment success and cancel pages**: Users are redirected to `/payment-success` or `/subscription-success` after payment, and `/cart` holds items before checkout.

---

## 8. Push Notifications (Firebase Cloud Messaging)

1. **Save FCM token**: A user's Firebase Cloud Messaging token can be saved to their user record via `/api/save-token` (POST).
2. **Send notification**: An admin or system can send a notification to a specific user or all users of a role. The notification is saved to the `notifications` collection and an FCM push is sent via Firebase Admin messaging via `/api/send-notification` (POST).
3. **Manage notifications**: Users can view their notifications via `/api/notifications` (GET by email), create notifications via POST, and mark a notification as read via PUT.
4. **Foreground notifications**: The `useNotifications` hook requests notification permission, retrieves the FCM token, and listens for foreground messages.

---

## 9. AI Features (Gemini)

1. **Medical report analyzer**: Upload and analyze medical reports (PDF/JPG/PNG) with Gemini 2.0 Flash via `/api/reprtanalyzer-ai` (POST). Supports initial analysis and follow-up questions with conversation history.
2. **Dashboard health tips**: Generate four short, personalized health tips from user stats via `/api/dashboard-ai` (POST, Gemini 2.0 Flash).
3. **Health recipe AI**: Get nutritionist-style food suggestions based on a user's health goal via `/api/health-recipe-ai` (POST, Gemini 2.0 Flash).
4. **Hospital chat bot**: Ask a hospital assistant questions about services, appointments, and directions via `/api/hospital-chat-bot` (POST, Gemini 2.0 Flash).
5. **AI health tips component**: The `AiHealthTips.jsx` component displays AI-generated tips on the user dashboard.

---

## 10. Challenges and Fitness Programs

1. **List challenges**: Available fitness challenges can be fetched via `/api/challenges` (GET).
2. **Join challenge**: Users can join a challenge with a start date via `/api/join-challenges` (POST). Users cannot join a challenge that has already started, and duplicate joins are prevented.
3. **Challenge details**: Challenge details are available on the challange-details page (`/challange-details`).
4. **Leaderboard**: A leaderboard page (`/leader-board`) and `LeaderBoardComponent` display user rankings.

---

## 11. Testimonials and Services

1. **View testimonials**: Testimonials with name, designation, photo, quote, and rating can be fetched via `/api/testimonials` (GET).
2. **Add testimonial**: Users can submit a testimonial via `/api/testimonials` (POST). Email and quote are required.
3. **View services**: Up to six platform services can be fetched via `/api/services` (GET).

---

## 12. Third-Party Integrations

1. **Stripe**: Used for appointment payments, premium subscriptions, checkout sessions, and webhook handling (`stripe`, `@stripe/stripe-js`, `@stripe/react-stripe-js`).
2. **Firebase Authentication**: Used for email/password login, signup, social login, and forgot password (`firebase`, `firebase-admin`).
3. **Firebase Cloud Messaging**: Used for push notifications (`firebase/messaging`, `firebaseAdmin.js`, `firebaseMessaging.js`).
4. **Google Gemini 2.0 Flash AI**: Used for medical report analysis, health tips, recipe suggestions, and hospital chat bot (called via the Google Generative Language REST API).
5. **Leaflet maps**: Used for map-based features (`leaflet`, `react-leaflet`).
6. **Charts**: Chart.js and Recharts are used for dashboards and stats visualization (`chart.js`, `react-chartjs-2`, `recharts`).
7. **PDF and spreadsheet**: jspdf and jspdf-autotable are used for PDF generation; xlsx is used for spreadsheet handling (`jspdf`, `jspdf-autotable`, `xlsx`, `pdf-parse`, `pdfjs-dist`).
8. **Data fetching**: TanStack Query is used for server state management (`@tanstack/react-query`).
9. **HTTP client**: Axios is used for API calls (`axios`).
10. **Forms**: React Hook Form is used for form handling (`react-hook-form`).
11. **Notifications/toasts**: React Hot Toast and SweetAlert2 are used for alerts and toasts (`react-hot-toast`, `sweetalert2`).
12. **Icons**: Lucide React and React Icons are used for icons (`lucide-react`, `react-icons`).
13. **Animations**: Framer Motion and Lottie React are used for animations (`framer-motion`, `lottie-react`).
14. **Theming**: Next Themes is used for dark/light mode switching (`next-themes`).
15. **Styling**: Tailwind CSS and daisyUI are used for UI styling (`tailwindcss`, `daisyui`).
16. **Dates**: Moment.js is used for date handling (`moment`).
17. **Unique IDs**: Nanoid is used to generate unique IDs (`nanoid`).
18. **Cookies**: The cookie package is used for cookie handling (`cookie`).
19. **Hugging Face**: The `@huggingface/inference` package is installed as a dependency.

---

## 13. Page Routes

### Public Pages
- `/login` — Login with Firebase Auth, social login, forgot password
- `/signup` — User registration
- `/aboutUs` — About us page
- `/add-fitness-info` — Add fitness information
- `/add-gym-plans` — Add gym plans (public)
- `/add-yoga-technique` — Add yoga technique (public)
- `/apply-for-doctor` — Apply to become a doctor
- `/become-premium-user` — Upgrade to premium user
- `/cart` — Shopping cart before checkout
- `/challange-details` — Challenge details
- `/doctor-details` — Doctor details page
- `/doctors` — List of doctors
- `/doctors-social-post` — Doctor social posts
- `/doctorspost` — Doctor post placeholder
- `/donation` — Donation page
- `/fitness` — Fitness page
- `/gym-plans` — Gym plans page
- `/hospitals` — Hospital directory page
- `/join-challange` — Join a challenge
- `/leader-board` — Leaderboard page
- `/organ-donation` — Organ donation page
- `/payment-success` — Payment success page
- `/profile` — User profile page
- `/progress` — Health progress page
- `/RecipeOfTheDay` — Recipe of the day page
- `/subscription-success` — Subscription success page
- `/user-dashboard` — User dashboard page
- `/userInteractions` — User interactions page
- `/wellness` — Wellness page
- `/yoga-technique` — Yoga technique page

### Dashboard Pages (role-based, under `/dashboard`)
- `/dashboard` — Redirects to role-based dashboard (admin / doctor / user)
- `/dashboard/admin` — Admin dashboard overview with stats and charts
- `/dashboard/admin/users` — User management (CRUD)
- `/dashboard/admin/doctors` — Doctor management
- `/dashboard/admin/reports` — Admin reports
- `/dashboard/admin/doctor-approval` — Approve/reject doctor applications
- `/dashboard/admin/add-gym-plans` — Add gym plans (admin)
- `/dashboard/admin/add-yoga-technique` — Add yoga technique (admin)
- `/dashboard/doctor` — Doctor dashboard overview (stats, schedule, performance)
- `/dashboard/doctor/[doctorId]/appointments` — Doctor's appointments
- `/dashboard/doctor/[doctorId]/available-time-slot` — Doctor availability
- `/dashboard/doctor/[doctorId]/patients` — Doctor's patients (paginated, searchable)
- `/dashboard/doctor/doctors-social-post` — Create doctor post
- `/dashboard/doctor/messages` — Chat with users
- `/dashboard/doctor/reports` — Doctor reports
- `/dashboard/user` — User dashboard overview
- `/dashboard/user/health-stats` — Health stats and BMI/calorie data
- `/dashboard/user/appointments` — User's appointments
- `/dashboard/user/medications` — Medication reminders
- `/dashboard/user/goals` — Health goals and progress
- `/dashboard/user/report-analyzer` — Medical report analyzer
- `/dashboard/user/doctor-chat` — Chat with doctor
- `/dashboard/user/add-donor` — Blood/organ donor registration
- `/dashboard/user/ehealth-report` — eHealth reports

---

## 14. Databases and Collections

- **carehive**: `users`, `doctors`, `userAppointments`, `hospitalData`, `donors` (blood/organ), `notifications`, `premiumUser`, `recipes`, `testimonials`, `services`, `chellanges`, `participants`
- **healthDB**: `blogs`, `reports`
- **gymDB**: `plans` (gym plans)
- **fitness**: `yogaTechniques`, `userTracking` (progress)
- **fitnessDB**: `userTracking` (alternate progress collection used by `/api/progress`)

---

## 15. Permission and Role-Based Functionality

- **Admin**: Full user CRUD, doctor approval/reject, all-doctor appointments view, gym plan and yoga technique management, notification sending to roles.
- **Doctor**: Manage own availability, view own appointments and patients, update appointment status, create posts, chat with users.
- **User**: Book and view appointments, track health stats/calories/goals/progress, set medication reminders, register as donor, analyze medical reports, chat with doctors, join challenges, upgrade to premium.
- **Role-based sidebar**: The `navItems.jsx` file defines separate navigation items for `user`, `doctor`, and `admin` roles, rendered by `DashboardLayout.jsx`.
- **Doctor verification**: Only verified doctors (`status.isVerified: true`) are returned by the public `/api/doctors` endpoint.
