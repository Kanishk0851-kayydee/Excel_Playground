# Excel Playground 🚀

An interactive, web-based "Excel Sandbox & Playbook" built to help students and professionals transition from passive tutorials to active, hands-on mastery. 

Live Demo: *(Link your Vercel deployment here once ready!)*

---

## ✨ Features

- **OS-Specific Instruction:** A simple onboarding gate that customizes all keyboard shortcuts instantly for **Windows** or **Mac** users.
- **Interactive Formula Sandbox:** A live, in-browser spreadsheet grid containing pre-loaded sample data. Users can type real Excel formulas and see results calculate in real-time.
- **Task-Oriented Directory:** Functions categorized by real-world problems (Data Cleanup, Analysis, Lookup & Connect) rather than dry, alphabetical lists.
- **Combo Recipes:** A dedicated learning track showing students how to combine multiple functions (e.g., `IFERROR` + `XLOOKUP` or `IF` + `AND`) to automate complex daily tasks.

---

## 🛠️ Tech Stack

- **Frontend Framework:** Next.js / React
- **Styling:** Tailwind CSS
- **Spreadsheet Engine:** Luckysheet / x-spreadsheet (Lightweight, web-based JS canvas grids)
- **Deployment:** Vercel

---

## 📂 Project Structure

```text
├── components/          # Reusable UI Components (Navbar, OS Switcher, SandboxGrid)
├── data/                # JSON files containing function documentation and mock datasets
├── pages/               # Application views (Home, Directory, ComboRecipes)
├── public/              # Static assets, logos, and icons
└── styles/              # Global styles and Tailwind configuration
