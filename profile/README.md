# Informer Tech

> **Smart decisions start here.** — Latest tech news, reviews, and expert insights, all in one place.

[![Website](https://img.shields.io/badge/Website-informertech.com-blue)](https://www.informertech.com)
[![Status](https://img.shields.io/badge/Status-Active%20Development-green)](https://www.informertech.com)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)
[![Contributions](https://img.shields.io/badge/Contributions-Welcome-brightgreen)](CONTRIBUTING.md)

---

## 📖 Table of Contents

- [Project Title](#-informer-tech)
- [Description](#-description)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Installation Instructions](#-installation-instructions)
- [Usage Examples](#-usage-examples)
- [Project Structure](#-project-structure)
- [Contributing Guidelines](#-contributing-guidelines)
- [License Information](#-license-information)
- [Contact Information](#-contact-information)

---

## 📝 Description

**Informer Tech** is a modern technology media platform dedicated to delivering clear, honest, and unbiased information about technology. Founded in 2018 by a group of editors, engineers, and data analysts, the platform was born from a simple frustration: too many "reviews" read like ads, and too many buying guides left readers more confused than informed.

Informer Tech provides comprehensive coverage across all major technology categories — including **AI, smartphones, gaming, cloud computing, consumer electronics, VPNs, audio, and more** — with expert analysis, transparent testing methodologies, and practical buying advice.

### Our Mission

To be your trusted source for clear, unbiased information. We help you make sense of the digital world, whether you want the latest updates or just need practical tips. No matter your experience level, we're here to guide you.

### Our Values

| Value | Description |
|---|---|
| **Unbiased Expertise** | We evaluate technology based on merit, not marketing. Strict independence from manufacturers. |
| **Inclusivity** | Tech is for everyone. We test across diverse use cases and budgets. |
| **Community-Centric Approach** | Your questions, concerns, and experiences shape our content. |
| **Innovation with Purpose** | We're interested in how technology can genuinely improve lives and solve problems. |

---

## ✨ Features

- 📰 **Latest Tech News** — Daily updates on the latest technology trends, releases, and industry developments
- 🔍 **Expert Reviews** — In-depth analysis from industry professionals with years of experience
- 🛒 **Buying Guides** — Practical, use-case-driven recommendations (remote work, travel, creator rigs, and more)
- 🤖 **AI Coverage** — Dedicated section for AI tools, platforms, models, and industry news
- 🎮 **Gaming Content** — Hardware guides, game news, PC build advice, and release predictions
- 📊 **Transparent Methodologies** — Every review outlines how we test: benchmarks, battery loops, audio measurements, camera scenarios, and more
- 🔄 **Ongoing Updates** — We revisit picks, track firmware updates, and adjust recommendations as the market evolves
- ⚡ **Fast, Focused Experience** — Built to get you answers fast. No clutter, no clickbait
- 📧 **Weekly Newsletter** — Get the latest tech news delivered straight to your inbox (weekly digest, no spam, unsubscribe anytime)

### Content Categories

| Category | Coverage |
|---|---|
| 📱 Phones | Smartphone reviews, comparisons, and buying advice |
| ☁️ Cloud | Cloud computing news, comparisons, and guides |
| 🤖 AI | AI tools, platforms, models, and industry analysis |
| 📺 TVs | Television reviews and display technology guides |
| 🎧 Audio | Headphones, speakers, and audio gear reviews |
| 💰 Deals | Curated tech deals and savings |
| 🎮 Gaming | Gaming hardware, news, and PC build guides |
| 🔒 VPN | Privacy tools, VPN comparisons, and security guides |

---

## 🛠 Tech Stack

Informer Tech is built as a **modern React-powered experience** designed to be fast, accessible, and easy to navigate.

| Layer | Technology |
|---|---|
| **Frontend** | React |
| **Content Management** | Headless CMS (studio.informertech.com) |
| **Image Optimization** | On-demand image processing & delivery pipeline |
| **Deployment** | Cloud-hosted with CDN |

> **Note:** The platform is in active development with new pages and features rolling out regularly.

---

## 📦 Installation Instructions

### Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** ≥ 18.x — [Download here](https://nodejs.org/)
- **npm** ≥ 9.x (comes bundled with Node.js) or **Yarn** ≥ 1.22
- **Git** — [Download here](https://git-scm.com/downloads)

### Step 1: Clone the Repository

```bash
git clone https://github.com/informertech/informertech.git
cd informertech
```

### Step 2: Install Dependencies

Using npm:

```bash
npm install
```

Or using Yarn:

```bash
yarn install
```

### Step 3: Set Up Environment Variables

Create a `.env` file in the root directory based on the provided `.env.example`:

```bash
cp .env.example .env
```

Configure the following variables:

```env
# Content Management
CMS_API_URL=https://studio.informertech.com
CMS_API_TOKEN=your_cms_api_token_here

# Image Service
IMAGE_SERVICE_URL=https://www.informertech.com/cgi/image

# Site Configuration
SITE_URL=https://www.informertech.com
NODE_ENV=development
```

### Step 4: Start the Development Server

Using npm:

```bash
npm run dev
```

Or using Yarn:

```bash
yarn dev
```

The development server will start at `http://localhost:3000`.

### Step 5: Build for Production

```bash
npm run build
npm run start
```

---

## 🚀 Usage Examples

### Browsing Content by Category

Visit the homepage to see the latest articles, editor's picks, and featured content. Navigate to specific categories using the category navigation:

```
https://www.informertech.com/ai           → AI tools & platforms
https://www.informertech.com/gaming       → Gaming news & hardware
https://www.informertech.com/cloud        → Cloud computing
https://www.informertech.com/deals        → Curated tech deals
https://www.informertech.com/latest       → All latest articles
https://www.informertech.com/categories   → Browse all categories
```

### Subscribing to the Newsletter

Join the community to receive a weekly digest of tech news, reviews, and exclusive insights:

```bash
# Newsletter signup is available on the homepage
# URL: https://www.informertech.com/#newsletter
```

### Fetching Latest Articles (API Example)

If the project exposes an API for content retrieval:

```javascript
// Example: Fetch latest articles
const response = await fetch('https://www.informertech.com/api/articles/latest');
const articles = await response.json();

articles.forEach(article => {
  console.log(`${article.title} — ${article.date}`);
  console.log(`Read more: ${article.url}\n`);
});
```

### Running Tests

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Generate coverage report
npm run test:coverage
```

### Linting & Formatting

```bash
# Run linter
npm run lint

# Auto-fix linting issues
npm run lint:fix

# Format code
npm run format
```

---

## 📁 Project Structure

```
informertech/
├── public/                  # Static assets (favicon, robots.txt, etc.)
├── src/
│   ├── components/          # Reusable UI components
│   │   ├── ArticleCard/
│   │   ├── CategoryNav/
│   │   ├── Newsletter/
│   │   └── ...
│   ├── pages/               # Page-level components/routes
│   │   ├── index.js         # Homepage
│   │   ├── article/
│   │   ├── category/
│   │   ├── contact/
│   │   └── about/
│   ├── hooks/               # Custom React hooks
│   ├── utils/               # Utility functions
│   ├── styles/              # Global styles & theme
│   ├── services/            # API & CMS integration
│   └── data/                # Static data & configurations
├── .env.example             # Environment variable template
├── .gitignore
├── package.json
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

---

## 🤝 Contributing Guidelines

We welcome contributions from the community! Whether it's fixing a bug, improving documentation, suggesting features, or reporting errors in our content — we appreciate your help.

### Ways to Contribute

- 🐛 **Report bugs** — Open an issue describing the problem with steps to reproduce
- ✨ **Suggest features** — Propose new features or enhancements
- 📝 **Improve documentation** — Fix typos, add examples, or clarify instructions
- 💻 **Submit code** — Fix bugs or implement features via pull requests
- 📰 **Report content errors** — Email us with the article URL and details about the error
- 🗣️ **Share feedback** — Tell us what topics matter most to you

### Contribution Workflow

1. **Fork** the repository
2. **Create a feature branch** from `main`:

   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make your changes** and commit with clear, descriptive messages:

   ```bash
   git commit -m "feat: add dark mode toggle to article pages"
   ```

   We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

   | Type | Description |
   |---|---|
   | `feat` | A new feature |
   | `fix` | A bug fix |
   | `docs` | Documentation changes |
   | `style` | Code style changes (formatting, etc.) |
   | `refactor` | Code refactoring without behavior changes |
   | `test` | Adding or updating tests |
   | `chore` | Maintenance tasks |

4. **Push** to your fork:

   ```bash
   git push origin feature/your-feature-name
   ```

5. **Open a Pull Request** against the `main` branch with:
   - A clear title and description
   - Reference to any related issues (`Closes #123`)
   - Screenshots or recordings for UI changes

### Code Style Guidelines

- Follow the existing ESLint and Prettier configurations
- Write meaningful commit messages
- Keep pull requests focused — one feature or fix per PR
- Add or update tests for new functionality
- Ensure all tests pass before submitting: `npm test`

### Reporting Issues

When opening an issue, please include:

- **Description**: Clear description of the issue
- **Steps to reproduce**: Detailed steps to recreate the problem
- **Expected behavior**: What you expected to happen
- **Actual behavior**: What actually happened
- **Environment**: OS, browser, Node.js version
- **Screenshots**: If applicable

---

## 📄 License Information

This project is licensed under the **MIT License**.

```
MIT License

Copyright (c) 2018–2026 Informer Tech

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

See the full license text in the [LICENSE](LICENSE) file.

---

## 📬 Contact Information

We'd love to hear from you! Our team typically responds within **24 hours**.

| Channel | Details |
|---|---|
| 🌐 **Website** | [https://www.informertech.com](https://www.informertech.com) |
| 📧 **Contact Page** | [https://www.informertech.com/contact](https://www.informertech.com/contact) |
| 📖 **About Page** | [https://www.informertech.com/about](https://www.informertech.com/about) |
| 🐛 **GitHub Issues** | [https://github.com/informertech/informertech/issues](https://github.com/informertech/informertech/issues) |

### Contact Topics

- **Report an error in an article** — Email us with the article URL and details about the error. We take accuracy seriously and will investigate and issue corrections promptly.
- **Guest post inquiries** — Reach out via the contact page for guest posting opportunities.
- **Advertising & partnerships** — Contact us for advertising and collaboration opportunities.
- **General feedback** — We actively engage with our community to address the topics that matter most to real users.

### Team Structure

| Team | Responsibilities |
|---|---|
| **Editorial** | Seasoned journalists and category specialists who test, compare, and verify claims, then translate findings into plain English |
| **Engineering** | Developers crafting a responsive, reliable site experience with quick load times, intuitive navigation, and robust search |
| **Data & Research** | Analysts who build testing frameworks, benchmark performance, and track price histories to surface real value |
| **Community & Support** | Listening to your questions and feedback to inform our guides and shape what we test next |

---

## 🙏 Acknowledgments

- Our editorial team for their dedication to unbiased, transparent reviews
- The engineering team for building a fast, accessible platform
- Our community of readers whose feedback shapes everything we do
- The open-source projects that power our development workflow

---

<p align="center">
  <strong>informertech.com</strong> — Smart decisions start here.
</p>

<p align="center">
  Made with care by the Informer Tech team · © 2018–2026
</p>

---
