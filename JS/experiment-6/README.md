# Experiment 6: Express.js Server Using FS Module

## Aim
To create a simple Express.js server that serves separate HTML files using the `fs` module through different routes.

## Technologies Used
- Node.js
- Express.js
- File System (`fs`) module
- HTML
- JavaScript

## Project Structure
```text
EXP6/
├── server.js
├── package.json
└── public/
    ├── index.html
    ├── about.html
    └── contact.html
```

## Installation Commands
```bash
npm init -y
npm install express
```

## Execution Command
```bash
node server.js
```

## Routes

| Route | Description |
|---|---|
| `/` | Home Page |
| `/about` | About Page |
| `/contact` | Contact Page |

## Important Concepts
- `express()` creates an Express application.
- `app.get()` defines GET routes.
- `fs.readFile()` reads HTML files.
- `path.join()` creates file paths.
- `res.send()` sends HTML content.
- `app.listen()` starts the server.

## Output
Server runs at `http://localhost:3000`.

Each route displays its respective HTML page.

## Result
Successfully created an Express.js server using the `fs` module to serve three separate HTML pages through different routes.