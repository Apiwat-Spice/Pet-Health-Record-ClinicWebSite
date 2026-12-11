# 🏥 Pet Health Record — Clinic Website (WebClinic)

A full-stack Node.js, Express, and EJS veterinary clinic management system that helps veterinarians, clinic staff, and clinic admins manage pets, appointments, medical visits, inpatient care (IPD), inventory, and billing receipts.

> **Part of the Pet Health Record Ecosystem**
> This repository is one of three connected applications sharing a unified **Supabase** database to serve pet owners, veterinary clinics, and public QR viewers:
>
> | Repository | Role | Users |
> | :--- | :--- | :--- |
> | [**Pets-Health-Record-MobileApp**](https://github.com/Apiwat-Spice/Pets-Health-Record-MobileApp) | Mobile App + REST API | Pet Owners |
> | [**Pet-Health-Record-ClinicWebSite**](https://github.com/Apiwat-Spice/Pet-Health-Record-ClinicWebSite) *(this repo)* | Clinic Management Web Portal | Vets & Clinic Staff |
> | [**Pet-Health-Record-QrGuestWebsite**](https://github.com/Apiwat-Spice/Pet-Health-Record-QrGuestWebsite) | Public QR Profile & PDF/Excel Export | Anyone scanning a pet's QR code |

---

## ✨ Features / Why Use It

WebClinic connects day-to-day veterinary operations directly to pet owners: every visit record, appointment update, or pet profile saved here immediately syncs to [Pets-Health-Record-MobileApp](https://github.com/Apiwat-Spice/Pets-Health-Record-MobileApp) and feeds treatment history exports on [Pet-Health-Record-QrGuestWebsite](https://github.com/Apiwat-Spice/Pet-Health-Record-QrGuestWebsite).

- **Clinic Dashboard**: High-level operational overview for active clinic accounts.
- **Pet & Pet Owner Management**: Register pet owners, manage pet profiles, and upload pet images to Cloudinary.
- **Appointments & Visit Records**: Review owner-booked or walk-in appointments, record symptoms, weight, diagnosis, treatment, and notes, and manage treatment plans.
- **Inpatient Department (IPD)**: Manage clinic rooms (`/ipd`) and create/track pet admission plans.
- **Medicine & Supply Stock Control**: Create, edit, and monitor clinic inventory (`/stock`).
- **Billing & PDF Receipts**: Create itemized receipts and generate downloadable PDF receipts using PDFKit (`/receipt`).
- **Staff & Veterinarian Role Management**: Add or remove vets and clinic staff (`/members`) with automated Gmail notifications containing onboarding credentials or account removal alerts.
- **Session Auth & OTP Security**: HTTP-only `express-session` authentication, active-account middleware (`requireActiveAccount`), bcrypt password hashing, and 5-minute Email OTP verification for password changes (`/settings`).

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** v18+ and **npm**
- A **Supabase** project with the shared Pet Health Record schema
- A **Cloudinary** account (for image storage)
- A **Gmail** account with an **App Password** (for OTP and staff account emails)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Apiwat-Spice/Pet-Health-Record-ClinicWebSite.git
   cd Pet-Health-Record-ClinicWebSite
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create a `.env` file in the project root using the variables listed in [Configuration](#-configuration).

4. **Start the development server**
   ```bash
   npm start
   # Runs `nodemon server` on http://localhost:3000 (or your configured PORT)
   ```

> **Running alongside the Mobile API locally?** Both this portal and `Pets-Health-Record-MobileApp/server` default to port `3000`. Set `PORT=3002` in this project's `.env` to run all three ecosystem services simultaneously.

---

## 💡 Usage

### Example: Completing a Veterinary Visit & Generating a Receipt

1. **Input**:
   - Open `http://localhost:3000/login` and sign in with a clinic admin, staff, or vet account.
   - Navigate to `/appointments` -> select a booked appointment (created from the mobile app or walk-in) -> open **Visit Record** (`/visit-records`) and submit symptoms, weight, diagnosis, and treatment with status `Completed` / `Finish`.
   - Open `/receipt` to create a receipt for the completed visit.
2. **Output**:
   - A downloadable **PDF receipt** is generated for the pet owner at checkout.
   - The completed medical record immediately becomes visible in the owner's **Visit History** inside [Pets-Health-Record-MobileApp](https://github.com/Apiwat-Spice/Pets-Health-Record-MobileApp) and automatically appears in the Excel export on [Pet-Health-Record-QrGuestWebsite](https://github.com/Apiwat-Spice/Pet-Health-Record-QrGuestWebsite).

### Main Route Map

| Route Prefix | Module |
| :--- | :--- |
| `/login`, `/register`, `/logout` | Clinic authentication & session management |
| `/`, `/pets`, `/pet-owners` | Dashboard, pets, and pet owners |
| `/appointments`, `/visit-records`, `/treatments` | Clinical scheduling & medical documentation |
| `/ipd` | Inpatient rooms & admission plans |
| `/stock` | Clinic inventory & stock tracking |
| `/receipt` | Receipt creation & PDF export |
| `/members` | Veterinarian & clinic staff management |
| `/settings` | Clinic settings & Email OTP password reset |

---

## ⚙️ Configuration

Create a `.env` file in the root directory:

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `SUPABASE_URL` | Yes | — | Shared Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Yes | — | Supabase Service Role key for server-side database operations |
| `JWT_SECRET` | Yes | — | Secret key used by `express-session` to sign session cookies |
| `CLOUDINARY_CLOUD_NAME` | Yes | — | Cloudinary cloud name for image uploads |
| `CLOUDINARY_API_KEY` | Yes | — | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Yes | — | Cloudinary API secret |
| `MAIL_USER` | Yes | — | Gmail address used by Nodemailer (`WebClinic`) for OTP & staff notices |
| `MAIL_APP_PASSWORD` | Yes | — | Gmail App Password for `MAIL_USER` |
| `PORT` | No | `3000` | Port for the Express server (set e.g. `3002` when running alongside the mobile API) |
| `DEBUG_CLINIC_SETTINGS` | No | *(unset)* | Optional debug flag for verbose logging in clinic settings controller |

---

## 🤝 Contributing & License

### Contributing

1. Fork this repository.
2. Create a feature branch: `git checkout -b feat/your-feature`.
3. Commit your changes with clear messages: `git commit -m "feat: add stock low-alert filter"`.
4. Push to your branch and open a Pull Request.

Please keep database queries and status values (e.g., `Finish` / `Completed` visit statuses) compatible with [Pets-Health-Record-MobileApp](https://github.com/Apiwat-Spice/Pets-Health-Record-MobileApp) and [Pet-Health-Record-QrGuestWebsite](https://github.com/Apiwat-Spice/Pet-Health-Record-QrGuestWebsite).

### License

Distributed under the **MIT License**. See [LICENSE](./LICENSE) for details.
