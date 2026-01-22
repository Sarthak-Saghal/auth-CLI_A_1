# 🔐 React Authentication 

A modern React authentication application featuring **Login, Signup, and Forgot Password flows**, built using **React Router DOM**, **Framer Motion**, and **React Icons**.

---
# DarkWave_Access_Portal

A **premium dark-mode authentication UI featuring smooth animations, secure visual cues, and polished interactions.**


## 📦 Dependencies Installation (Required)

Before running the project, install the following dependencies:

### ▶ React Router DOM  
Used for client-side routing and navigation.

```bash
npm install react-router-dom


```
### Framer Motion
``` bash
npm install framer-motion
```
### React Icons

```bash
npm install react-icons
```

## ✨ Features

- User Signup
- Login (route ready)
- Forgot Password (route ready)
- Client-side routing with React Router
- Smooth animations using Framer Motion
- Scalable SVG icons with React Icons
- Clean and modular component structure

---

## 🛠 Tech Stack


- React
- React Router DOM
- Framer Motion
- React Icons
- Vite / CRA (based on your setup)

---

## 🔗 Application Routing Structure

The application routing is defined as follows:

```jsx
import { Route, Routes } from 'react-router-dom'
import Signup from './pages/Signup'
import Signin from './pages/Signin'
import Forgotpassword from './pages/Forgotpassword'

const App = () => {
  return (
    <div>
      <Routes>
        <Route path='/' element={<Signup />} />
        <Route path='/PUI/login' element={<Signin />} />
        <Route path='/PUI/login/forgot-password' element={<Forgotpassword />} />
      </Routes>
    </div>
  )
}

export default App

```