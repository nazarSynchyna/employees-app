# Employees App

A modern, interactive React-based employee management application that enables companies to efficiently manage employee records, track salary information, and monitor performance bonuses in real-time.

---

## 🔗 Live Demo

**[View Live Demo on GitHub Pages](https://nazarsynchyna.github.io/employees-app/)**

---

## ✨ Key Features

- **Employee Management** – Add, view, and delete employee records with ease
- **Search Functionality** – Quickly search employees by name in real-time
- **Filtering Options** – Filter employees by promotion status or salary threshold (>$1000)
- **Salary Tracking** – Edit and manage employee salaries with input validation
- **Bonus Monitoring** – Track employees eligible for bonuses and salary increases
- **Toggle Properties** – Mark employees for salary increases or promotions
- **Real-time Statistics** – View total employee count and bonus eligibility metrics
- **Responsive Design** – Clean, professional UI with Bootstrap styling

---

## 🛠 Tech Stack

| Technology | Purpose |
|---|---|
| **React 19.2** | UI framework for building dynamic components |
| **Vite 8.2** | Lightning-fast build tool and dev server |
| **Bootstrap 5.3** | Responsive CSS framework for styling |
| **Font Awesome 7.3** | Icon library for intuitive UI elements |
| **ESLint** | Code quality and consistency checking |
| **gh-pages** | GitHub Pages deployment automation |
| **CSS** | Custom styling (75.7% of codebase) |

---

## 🚀 Local Setup & Getting Started

### Prerequisites
- **Node.js** (v16 or higher)
- **npm** (v7 or higher)
- **Git**

### Installation Steps

#### 1. Clone the Repository
```bash
git clone https://github.com/nazarSynchyna/employees-app.git
cd employees-app
```

#### 2. Install Dependencies
```bash
npm install
```

#### 3. Run the Development Server
```bash
npm run dev
```

The application will be available at `http://localhost:5173` by default. Vite provides Hot Module Replacement (HMR) for instant updates during development.

#### 4. Build for Production
```bash
npm run build
```

This creates an optimized production build in the `dist/` folder, ready for deployment.

#### 5. Preview Production Build (Optional)
```bash
npm run preview
```

---

## 📤 Deployment with gh-pages

The project is configured to deploy automatically to GitHub Pages using the `gh-pages` package.

### Deployment Instructions

#### 1. Ensure GitHub Pages is Enabled
- Go to your repository settings on GitHub
- Navigate to **Settings → Pages**
- Set the source branch to the default branch (main)
- Enable GitHub Pages

#### 2. Deploy Your Application
```bash
npm run deploy
```

This command will:
1. Automatically build the production-ready code (`npm run build`)
2. Deploy the `dist/` folder to the `gh-pages` branch
3. Make your app live at `https://nazarsynchyna.github.io/employees-app/`

#### Automated Deployment Workflow
The `package.json` includes a `predeploy` script that automatically runs the build before deployment:
```json
{
  "predeploy": "npm run build",
  "deploy": "gh-pages -d dist"
}
```

**Note:** Make sure your GitHub repository is public for GitHub Pages to work.

---

## 📦 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server with HMR |
| `npm run build` | Create an optimized production build |
| `npm run preview` | Preview the production build locally |
| `npm run deploy` | Build and deploy to GitHub Pages |
| `npm run lint` | Run ESLint to check code quality |

---

## 📁 Project Structure

```
employees-app/
├── src/
│   ├── components/
│   │   ├── app/              # Main application component
│   │   ├── app-info/         # Statistics display
│   │   ├── app-filter/       # Filter controls
│   │   ├── search-panel/     # Search functionality
│   │   ├── employees-list/   # Employee list display
│   │   ├── employees-list-item/  # Individual employee card
│   │   └── employees-add-form/   # Form to add new employees
│   ├── main.jsx              # Application entry point
│   └── App.css               # Global styles
├── index.html                # HTML template
├── vite.config.js            # Vite configuration
├── package.json              # Project metadata and dependencies
└── README.md                 # Project documentation
```

---

## 🎨 Component Architecture

The application follows a component-based architecture with the following hierarchy:

- **App** (Main container component)
  - **AppInfo** (Displays employee statistics)
  - **SearchPanel** (Employee search)
  - **AppFilter** (Filtering options)
  - **EmployeesList** (List container)
    - **EmployeesListItem** (Individual employee records)
  - **EmployeesAddForm** (Add new employees)

---

## 🔧 Configuration

### Vite Configuration
The `vite.config.js` is configured with:
- React plugin support for JSX transformation
- Base path set to `/employees-app/` for GitHub Pages deployment

### Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)

---

## 📝 License

This project is open source and available for personal and commercial use.

---

## 👤 Author

**Nazar Synchyna**  
[GitHub Profile](https://github.com/nazarSynchyna)

---

## 💡 Tips & Best Practices

- **Development:** Use `npm run dev` for local development with hot reload
- **Before Deploying:** Always run `npm run lint` to check code quality
- **Production:** Run `npm run build` to verify the build before deploying
- **Troubleshooting:** Clear your browser cache if styles or content appear outdated

---

**Happy coding! 🎉**
