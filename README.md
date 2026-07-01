# 🍔 Food Paradise

> **Your ultimate digital dining experience.** A modern, dynamic food-ordering web application built with React 19, designed for seamless navigation and visually stunning interactions.

Welcome to **Food Paradise**! This project showcases a premium e-commerce frontend tailored for restaurants, featuring interactive product catalogs, a sleek slide-out cart, and intuitive checkout tracking.

## 📸 Screenshots

<p align="center">
  <img src="./outputs/homescreen.png" alt="Home Screen" width="800">
</p>
<p align="center">
  <img src="./outputs/menu.png" alt="Menu" width="400">
  <img src="./outputs/orderpage.png" alt="Order Page" width="400">
</p>

## ✨ Features

- **Dynamic Product Catalog**: Browse a wide variety of delicious food items beautifully presented with `ProductCard` and detailed in `ProductModal`.
- **Interactive Cart**: A smooth, slide-out `CartDrawer` that makes managing your order a breeze.
- **Real-time Checkout Tracking**: Follow your order from preparation to delivery with the `CheckoutTracker`.
- **Modern UI/UX**: Built with Tailwind CSS v4 for a premium, responsive design, and enriched with `framer-motion` for fluid micro-animations.
- **Fast & Optimized**: Scaffolded with Vite for lightning-fast HMR and optimized production builds.

## 🛠️ Tech Stack

- **Frontend Framework**: [React 19](https://react.dev/)
- **Build Tool**: [Vite](https://vitejs.dev/)
- **Animations**: [Framer Motion](https://www.framer.com/motion/)
- **Icons**: [Lucide React](https://lucide.dev/)
- **Backend/Server**: Express (Custom dev-server setup)

## 🚀 Getting Started

Follow these steps to run the project locally on your machine.

### Prerequisites

- Node.js (v18 or higher recommended)
- npm or yarn

### Installation

1. Clone the repository and navigate to the project directory:
   ```bash
   cd food-paradise-js
   ```

2. Install the dependencies:
   ```bash
   npm install
   ```

3. Configure Environment Variables:
   - Create a `.env` file in the root directory.
   - Add your necessary keys to the `.env` file.

### Running the App

To start both the Vite development server and the Express backend simultaneously, run:

```bash
npm run start
```
*Alternatively, you can run `npm run dev-server`.*

The frontend will be available at `http://localhost:5173`.

## 📂 Project Structure

- `src/components/`: Contains all the reusable UI components (`Header`, `ProductCard`, `CartDrawer`, etc.).
- `src/data/`: Holds the mock data, such as `products.js`.
- `index.html`: The main entry point for the Vite app.
- `package.json`: Manages project dependencies and scripts.

## 📜 Scripts

- `npm run dev`: Starts the Vite dev server only.
- `npm run start` / `npm run dev-server`: Starts both the Vite server and Express backend.
- `npm run build`: Builds the app for production.
- `npm run preview`: Previews the production build locally.
- `npm run clean`: Cleans up the `dist` directory.

---

*Bon Appétit! Enjoy building and using Food Paradise.* 🍕🌮🥗
