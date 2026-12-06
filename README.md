# 🧮 Numerical Methods Full-Stack Web Application


🔗 **Live Demo:** https://numer-project-smoky.vercel.app/

💻 **Source Code:** https://github.com/m4xkyy/Numerical-Computation-Web-Application



## 🎯 Project Overview
An interactive full-stack web application designed to solve, visualize, and log numerical analysis computations. Built with a clean separation of concerns—encapsulating mathematical algorithms into reusable JavaScript classes while providing real-time LaTeX rendering, interactive convergence plots, and calculation history tracking.

## 🛠️ Key Technical Highlights
* **Object-Oriented Solver Architecture:** Implemented numerical algorithms (such as `BisectionMethod`) as standalone ES6 classes, decoupling core mathematical logic from React UI components.
* **Real-Time LaTeX Math Preview:** Integrated `react-katex` to dynamically parse user-input expressions into formatted mathematical equations as they type.
* **Interactive Data Visualization:** Used `react-plotly.js` to plot iteration-by-iteration root approximations ($X_M$) against function values ($f(X_M)$), paired with detailed error-tracking tables.
* **Full-Stack History Persistence:** Connected the React frontend to a backend REST API (`POST /api/history`) to automatically record executed methods and equations.

## 💻 Tech Stack
* **Frontend:** React, JavaScript (ES6+), CSS
* **Math & Visualization:** `mathjs` (Expression Evaluator), `react-katex` (LaTeX Rendering), `react-plotly.js` (Interactive Graphs)
* **Backend Integration:** RESTful API (`http://localhost:5000/api/history`)

## 🚀 Getting Started
1. Install frontend dependencies:
   ```bash
   npm install react-katex katex react-plotly.js plotly.js mathjs
<img width="1242" height="942" alt="image" src="https://github.com/user-attachments/assets/09b47792-a3ed-46e5-ad72-dffdabde1349" />
