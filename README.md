<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/17f851e5-9298-4ba5-b546-e7ec62fa824d" />

# Prasad's Cleaning LLC

A web platform for a local cleaning business — built as a Senior Project for CSC 190/191 at California State University, Sacramento.

## Synopsis

Prasad’s Cleaning Services LLC is a local Sacramento cleaning business that offers cleaning services in the greater Sacramento area and the Bay Area. The web application provides prospective and recurring customers with informational pages to detail services offered by the business, a platform to conveniently set up a cleaning appointment or request a quote, and a dedicated customer portal page for interacting with the business. Additionally, the website includes an admin dashboard page for the business owner, Nigel Prasad, to manage customer appointments, incoming quotes from prospective customers, and update site content, such as the services page. The website functions as a centralized web tool for the company that simplifies appointment scheduling for the customer and improves workflow efficiency for the business owner.  

## Tech Stack

- React
- Java Spring Boot
- Node.js
- Deno

## Getting Started

First, download the necessary packages:

```bash
npm install
```

Then, run the development server:

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in the browser.

### Available Scripts

- `npm run dev` — start the local development server
- `npm run build` — create a production build
- `npm run preview` — preview the production build locally

### Code Layout

- `src/pages/` — route-level pages (Home, Services, Contact, Customer Portal, Admin Dashboard, etc.)
- `src/components/` — shared UI (Header, Footer)
- `src/data/` — static content and mock data
- `src/ServicesImages/` — imagery for service offerings
- `assets/` — brand assets (logo, etc.)

## Contributing

- *main* — stable branch
- Create a pull request to `main` whenever a feature is complete.

### Example Workflow in Git

We will use the creation of a `customer-login` feature as an example.

1. Create a new branch for the feature you are creating:

```bash
git checkout dev
git pull origin dev
git checkout -b feat/customer-login
```

2. Commit your work and push the branch:

```bash
git add .
git commit -m "feat: add customer login form"
git push -u origin feat/customer-login
```

3. Open a pull request from `feat/customer-login` into `dev` on GitHub.

## Testing

The project has four kinds of tests:

- **Unit tests** (Vitest + React Testing Library) check one page or component at a time, with Supabase faked.
- **Email notification tests** (Deno) check the emails our Supabase Edge Functions send. No real email is sent.
- **Functional tests** (Selenium + pytest) run the whole site in a real Chrome browser.
- **Security attack tests** (pytest) try attacks like SQL injection and forged tokens against the backend.

Unit tests and email notification tests run automatically on every pull request. Selenium and security tests are run by hand.

```
npm run test:run            # run all unit tests
npm run test:coverage       # show which lines the tests cover
```

See the [Testing Guide](Testing/README.md) for how to write tests and run each kind.

## Deployment

### Local Deployment Setup

Follow the instructions for your operating system to clone and run the project locally.

The local website runs at:

```text
http://localhost:5173
```

---

### Windows

1. Install [Git for Windows](https://git-scm.com/).
2. Install [Node.js 22 LTS or newer](https://nodejs.org/).
3. Open PowerShell, Windows Terminal, or the VS Code terminal.
4. Verify the installations:

```powershell
git --version
node --version
npm --version
```

5. Clone the repository:

```powershell
cd $HOME\Documents
mkdir GitHub
cd GitHub
git clone https://github.com/SIMPL3IFY/Prasad-cleaning-LLC.git
cd Prasad-cleaning-LLC
```

6. Install dependencies and start the website:

```powershell
npm install
npm run dev
```

7. Open the localhost URL shown in the terminal.

---

### macOS

1. Install [Node.js 22 LTS or newer](https://nodejs.org/).
2. Open Terminal and verify Git, Node.js, and npm:

```bash
git --version
node --version
npm --version
```

> If Git is missing, macOS will usually prompt you to install the Xcode Command Line Tools.

3. Clone the repository:

```bash
cd ~/Documents
mkdir GitHub
cd GitHub
git clone https://github.com/SIMPL3IFY/Prasad-cleaning-LLC.git
cd Prasad-cleaning-LLC
```

4. Install dependencies and start the website:

```bash
npm install
npm run dev
```

5. Open the localhost URL shown in the terminal.

---

### Linux

The following instructions use Ubuntu or another Debian-based distribution.

1. Install Git:

```bash
sudo apt update
sudo apt install git
```

2. Install [Node.js 22 LTS or newer](https://nodejs.org/).

3. Verify the installations:

```bash
git --version
node --version
npm --version
```

4. Clone the repository:

```bash
cd ~/Documents
mkdir -p GitHub
cd GitHub
git clone https://github.com/SIMPL3IFY/Prasad-cleaning-LLC.git
cd Prasad-cleaning-LLC
```

5. Install dependencies and start the website:

```bash
npm install
npm run dev
```

6. Open the localhost URL shown in the terminal.

---

### Verify the Setup

From the project root, run:

```bash
npm run test:run
npm run build
```

If both commands complete successfully, the local development environment is ready.

> **Important:** The `.env` values may connect the local website to the live Supabase project. Do not submit real quotes, modify customer data, change settings, or otherwise alter production data without authorization.


## ERD and Database Schema
Entity-Relationship Diagram (CSC 191 Implementation)

Solid lines are foreign keys. Dotted lines show a quote being moved to another table when it is accepted, declined or cancelled. `original_quote_id` keeps the id it had in `quotes`.

<img width="900" alt="Entity-relationship diagram of the Supabase tables" src="public/assets/erdPCLLC.png" />

Database Schema (Supabase - CSC 191 Implementation)
<br>
<img width="700" alt="Database overview of project" src="public/assets/databasePCLLC.png" />

## Landing Page
<img width="800" height="700" alt="image" src="public/assets/LandingPage1.jpg" />
<br>
<img width="800" height="700" alt="image" src="public/assets/LandingPage2.jpg" />

## Contact Page
<img width="800" height="700" alt="image" src="public/assets/Contact Us page.jpg"/>

When A user wants to contact the client with a job, they can submit a request via this page.

## Admin Dashboard 
<img width="800" height="700" alt="image" src="public/assets/AdminDashboard.jpg" />

The view the admin/client will see when attemping to manage quotes.

## Customer Portal
<img width="800" height="700" alt="image" src="public/assets/CustomerPortal.jpg" />

The view a signed in customer will see when they wish to submit a review or rebook services.



## Contributors

- Thinh Nguyen          - tpnguyen@csus.edu
- Avneet Singh          - aasingh@csus.edu
- Larry Vang            - larryvang@csus.edu
- Rahul Chand           - rahulchand@csus.edu
- Sulvana Abushawish    - Sabushawish@csus.edu
- Tuong Lo              - tuonglo@csus.edu
- Amaan Habib           - amaanhabib@csus.edu
- Simrit Bajwa          - sbajwa2@csus.edu
