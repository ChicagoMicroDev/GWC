# Ghostwriter Customz

[![Deploy to GitHub Pages](https://github.com/ChicagoMicroDev/GWC/actions/workflows/deploy.yml/badge.svg)](https://github.com/ChicagoMicroDev/GWC/actions/workflows/deploy.yml)

**Live Site:** [https://chicagomicrodev.github.io/GWC/](https://chicagomicrodev.github.io/GWC/)

A multi-page web application built for **Ghostwriter Customz**, a custom apparel shop specializing in full-color sublimation and cut vinyl (HTV) t-shirts. Customers can browse print tiers, explore Bring-Your-Own-Shirt rates and add-ons, calculate an instant project estimate, and view ordering details.

## Features

- **Multi-Page Client Routing**: Built with React Router v7 (`HashRouter` for reliable deep-link refreshes on GitHub Pages) across Home, Services, Estimator, Order Info, and About pages.
- **Interactive Price Estimator**: Lets customers configure shirt quantities, coverage tiers, and add-ons for quick ballpark quotes.
- **Scroll-Reveal UI**: Smooth route-aware `IntersectionObserver` reveal animations and scroll restoration.
- **Automated Deployment**: GitHub Actions workflow builds with Vite and deploys automatically to GitHub Pages on push to `main`.

## Tech Stack

- **React 19**
- **React Router 7**
- **Vite 7**
- **GitHub Actions & GitHub Pages**

## Local Development

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```
