# Personal Website

A production-grade personal website showcasing portfolio, blog, and interactive projects. Built with modern web technologies following industry best practices.

## Tech Stack

- **Framework:** [Next.js 14](https://nextjs.org/) with App Router
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **Database:** [Supabase](https://supabase.com/) (PostgreSQL)
- **ORM:** [Prisma](https://www.prisma.io/)
- **Deployment:** [Vercel](https://vercel.com/)

## Features

- Portfolio showcase with project filtering
- Blog with markdown support
- Admin CMS for content management
- Contact form with backend processing
- Dark/Light mode toggle
- Fully responsive design
- SEO optimized

## Getting Started

### Prerequisites

- Node.js 20+
- npm 10+

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Pumpernickel01/personal-website.git
   cd personal-website
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Set up environment variables:

   ```bash
   cp .env.example .env.local
   ```

4. Run the development server:

   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Scripts

| Command                | Description                  |
| ---------------------- | ---------------------------- |
| `npm run dev`          | Start development server     |
| `npm run build`        | Build for production         |
| `npm run start`        | Start production server      |
| `npm run lint`         | Run ESLint                   |
| `npm run lint:fix`     | Run ESLint with auto-fix     |
| `npm run format`       | Format code with Prettier    |
| `npm run format:check` | Check code formatting        |
| `npm run typecheck`    | Run TypeScript type checking |

## Project Structure

```
personal-website/
├── .github/              # GitHub templates and workflows
├── public/               # Static assets
├── src/
│   ├── app/              # Next.js App Router pages
│   ├── components/       # React components
│   ├── lib/              # Utility functions
│   ├── hooks/            # Custom React hooks
│   └── types/            # TypeScript type definitions
├── tests/                # Test files
└── prisma/               # Database schema
```

## Development Workflow

### Branch Strategy

- `main` - Production branch
- `develop` - Integration branch
- `feature/*` - Feature branches
- `fix/*` - Bug fix branches

### Commit Convention

This project follows [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

Types: feat, fix, docs, style, refactor, test, chore
```

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

**Paulius Budreika**

---

Built with Next.js and deployed on Vercel.
