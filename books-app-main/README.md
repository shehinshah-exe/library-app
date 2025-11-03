# 📚 Books & Authors Library

A modern full-stack web application for managing books and authors, built with React, TypeScript, and C# ASP.NET Core.


---

## 🎯 Overview

This application provides a comprehensive platform for book enthusiasts to discover, organize, and manage their reading collections. Users can browse books, explore author profiles, and enrich their library with data from the Google Books API.

**Live Demo:** [View Application](https://books-query.netlify.app/)

---

## ✨ Features

### Current Implementation

- 📖 **Book Management** - Browse, search, and add books to your collection
- 👤 **Author Profiles** - View detailed author information and their published works
- 🔍 **Smart Search** - Real-time search across books and authors
- 📱 **Responsive Design** - Seamless experience across desktop, tablet, and mobile
- 🎨 **Modern UI** - Clean interface built with Tailwind CSS
- ⚡ **Fast Performance** - Lightning-fast load times with Vite

### Coming Soon

- 🌐 **Google Books Integration** - Automatic cover images and metadata
- ⭐ **Favorites System** - Save and organize your favorite books
- 📊 **Reading Statistics** - Track your reading progress
- 🔐 **User Authentication** - Personal book collections

---

## 🛠️ Tech Stack

### Frontend
- **React 18** - Modern UI library with hooks
- **TypeScript** - Type-safe JavaScript for better developer experience
- **Vite** - Next-generation frontend tooling
- **Tailwind CSS** - Utility-first CSS framework
- **Lucide React** - Beautiful icon library

### Backend
- **C# / ASP.NET Core** - RESTful API
- **Entity Framework Core** - Object-relational mapping
- **SQL Server** - Relational database

### External APIs
- **Google Books API** - Book metadata and cover images

---

## 📁 Project Structure

```
books-app/
├── src/
│   ├── components/          # Reusable UI components
│   │   ├── BookCard.tsx     # Individual book display card
│   │   ├── AuthorCard.tsx   # Author profile card
│   │   ├── AddBookForm.tsx  # Form for adding new books
│   │   └── AddAuthorForm.tsx # Form for adding new authors
│   ├── services/            # API integration layer
│   │   ├── booksService.ts  # Books API calls
│   │   └── authorsService.ts # Authors API calls
│   ├── types/               # TypeScript type definitions
│   │   ├── Book.ts          # Book type interface
│   │   └── Authors.ts       # Author type interface
│   ├── mockData/            # Development mock data
│   │   └── staticData.ts    # Sample books and authors
│   ├── App.tsx              # Main application component
│   ├── App.css              # Component styles
│   ├── main.tsx             # Application entry point
│   └── index.css            # Global styles (Tailwind)
├── public/                  # Static assets
├── package.json             # Dependencies and scripts
├── tsconfig.json            # TypeScript configuration
├── vite.config.ts           # Vite build configuration
└── README.md                # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:
- **Node.js** (v20.19.0 or higher recommended)
- **npm** (v11.0.0 or higher)
- **Git**
- **C# Backend API** (running on `http://localhost:7090`)

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/web-rest-api/books-app.git
   cd books-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   - Navigate to `http://localhost:5173`
   - The app should be running with hot-reload enabled

### Build for Production

```bash
npm run build
```

The optimized production build will be in the `dist/` folder.

---

## 🔌 API Integration

### Backend Endpoints

The application connects to a C# ASP.NET Core backend API running on `http://localhost:7090/api`.

#### Books Endpoints
```
GET    /api/Books           - Fetch all books
GET    /api/Books/{id}      - Fetch a specific book
POST   /api/Books           - Create a new book
PUT    /api/Books/{id}      - Update a book
DELETE /api/Books/{id}      - Delete a book
```

#### Authors Endpoints
```
GET    /api/Authors         - Fetch all authors
GET    /api/Authors/{id}    - Fetch a specific author
POST   /api/Authors         - Create a new author
PUT    /api/Authors/{id}    - Update an author
DELETE /api/Authors/{id}    - Delete an author
```

### Google Books API (Coming Soon)

Base URL: `https://www.googleapis.com/books/v1`

**Example Request:**
```bash
GET https://www.googleapis.com/books/v1/volumes?q=isbn:9780061120084
```

This will fetch additional metadata including:
- High-resolution cover images
- User ratings and reviews
- Publisher details
- Page count and publication info

---

## 💡 Usage Guide

### Adding a Book

1. Click on the **"+ Add Book"** tab in the navigation
2. Fill in the book details:
   - Title
   - Author (select from dropdown)
   - ISBN
   - Published Year
   - Description
   - Cover URL
3. Click **"Add Book"** to save

### Adding an Author

1. Click on the **"+ Add Author"** tab
2. Enter author information:
   - Name
   - Biography
   - Birth Year
   - Country
3. Click **"Add Author"** to save

### Searching

- Use the search bar to find books by title or ISBN
- Switch to the Authors tab to search by author name or country
- Results update in real-time as you type

---

## 🐛 Troubleshooting

### CORS Errors

If you see CORS errors in the browser console:

**Solution:** Ensure your C# backend has CORS configured in `Program.cs`:

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowFrontend",
        policy => policy
            .WithOrigins("http://localhost:5173")
            .AllowAnyMethod()
            .AllowAnyHeader());
});

app.UseCors("AllowFrontend");
```

### Backend Connection Issues

**Problem:** "Failed to load data" error message

**Solutions:**
1. Verify your backend is running on `http://localhost:7090`
2. Test backend directly: visit `http://localhost:7090/api/Books` in your browser
3. Check backend console for errors
4. Ensure database connection is working

### TypeScript Errors

**Problem:** Type errors in your IDE

**Solutions:**
1. Restart your TypeScript server in VS Code
2. Run `npm install` again to ensure all types are installed
3. Check that your `tsconfig.json` is properly configured

### Port Already in Use

**Problem:** `Port 5173 is already in use`

**Solution:**
```bash
# Kill the process using the port (Windows)
netstat -ano | findstr :5173
taskkill /PID <PID> /F

# Or use a different port
npm run dev -- --port 3000
```

---

## 📝 Development Notes

### Code Style

- **Components:** PascalCase (e.g., `BookCard.tsx`)
- **Functions:** camelCase (e.g., `fetchAllBooks`)
- **Constants:** UPPER_SNAKE_CASE (e.g., `API_BASE_URL`)
- **Types/Interfaces:** PascalCase (e.g., `Book`, `Author`)

### Git Workflow

```bash
# Create a feature branch
git checkout -b feature/add-favorites

# Make your changes and commit
git add .
git commit -m "feat: add favorites functionality"

# Push to remote
git push origin feature/add-favorites
```

---

## 🤝 Contributing

This is a personal learning project, but suggestions and feedback are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is open source and available for educational purposes.

---

## 👨‍💻 Author

**Galip Ata**

- GitHub: [@your-username](https://github.com/your-username)
- Email: your.email@example.com

---

## 🙏 Acknowledgments

- **Web REST API Course** - For the project structure and requirements
- **React Documentation** - For excellent learning resources
- **Tailwind CSS** - For the utility-first CSS framework
- **Google Books API** - For providing book metadata

---

## 📚 Learning Resources

- [React Documentation](https://react.dev/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Vite Guide](https://vitejs.dev/guide/)
- [Google Books API Docs](https://developers.google.com/books)

---

<div align="center">
  <p>Built with ❤️ and ☕</p>
  <p>⭐ Star this repo if you find it helpful!</p>
</div>