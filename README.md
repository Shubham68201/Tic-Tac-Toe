Tic-Tac-Toe

A classic implementation of the Tic-Tac-Toe (Noughts and Crosses) game built using React and Vite. This project focuses on a clean, component-based structure to handle game logic and user interface.

🚀 Live Demo

You can try the game live here:
https://shubham68201.github.io/Tic-Tac-Toe/

✨ Features

Classic Gameplay: Play the traditional 3x3 Tic-Tac-Toe game.

Win/Draw Detection: Automatically detects and announces the winner (X or O) or a draw.

Component-Based Design: Structured with reusable React components (Grid, Card, Icon).

Modern Tooling: Built using Vite for a fast development experience.

💻 Tech Stack

Frontend: React.js

Language: JavaScript (ES6+)

Styling: CSS

Build Tool: Vite

📁 Project Structure

The file structure is organized around React components and game logic:

```text
tic-tac-toe/
├── public/
│   └── vite.svg
├── src/
│   ├── assets/
│   │   └── react.svg
│   ├── components/
│   │   ├── Card/           # Individual cell/square component
│   │   │   ├── Card.css
│   │   │   └── Card.jsx
│   │   ├── Grid/           # The main 3x3 game board component
│   │   │   ├── Grid.css
│   │   │   └── Grid.jsx
│   │   └── Icon/           # Component for rendering X or O
│   │       └── Icon.jsx
│   ├── helpers/
│   │   └── checkWinners.js # Core game logic to check for a winning state
│   ├── App.css
│   ├── App.jsx             # Main application component
│   ├── index.css
│   └── main.jsx            # Entry point (renders App)
├── .gitignore
├── eslint.config.js
├── index.html              # HTML file
├── package-lock.json
├── package.json
├── README.md
└── vite.config.js
```

🛠️ Installation

To run this project locally, follow these steps:

Clone the repository:

git clone [https://github.com/Shubham68201/Tic-Tac-Toe.git](https://github.com/Shubham68201/Tic-Tac-Toe.git)
cd Tic-Tac-Toe


Install dependencies:

npm install
# or
yarn install


Start the development server:

npm run dev
# or
yarn dev


The application will typically open at http://localhost:5173.

🤝 Contributing

Contributions are always welcome! If you have suggestions or want to report a bug, please open an issue or submit a pull request.

📄 License

This project is licensed under the MIT License. See the LICENSE file for more details.

Created by Shubham68201
