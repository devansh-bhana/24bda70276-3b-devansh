# Library Management System

A simple web application for managing a personal library collection built with Next.js, React, and TypeScript.

## Features

- Add new books with title and author
- Search books by title or author
- Remove books from the collection
- Responsive design with Tailwind CSS

## Tech Stack

- **Framework:** Next.js 16
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **Linting:** ESLint

## Getting Started

### Prerequisites

- Node.js (version 18 or higher)
- pnpm package manager

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd 24bda70271-3b-kulish
   ```

2. Install dependencies:
   ```bash
   pnpm install
   ```

3. Run the development server:
   ```bash
   pnpm dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

## Available Scripts

- `pnpm dev` - Start the development server
- `pnpm build` - Build the application for production
- `pnpm start` - Start the production server
- `pnpm lint` - Run ESLint for code linting

## Usage

1. **Adding Books:** Enter the book title and author in the input fields and click "Add Book".
2. **Searching Books:** Use the search bar to filter books by title or author.
3. **Removing Books:** Click the "Remove" button next to any book to delete it from the collection.

## Project Structure

```
app/
├── globals.css          # Global styles
├── layout.tsx           # Root layout component
└── page.tsx             # Main page component
public/                  # Static assets
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests and linting
5. Submit a pull request

## License

This project is private and for educational purposes.