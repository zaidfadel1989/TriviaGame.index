# Trivia Game 🎯

An interactive and engaging trivia game built with JavaScript and jQuery that tests your knowledge across various topics with timed challenges!

## 🚀 Live Demo

Play the game here: [Trivia Game Demo](https://zaidfadel89.github.io/TriviaGame.index/)

## 📖 About

Trivia Game is a web-based quiz application that challenges players with timed questions across multiple categories. Built as a learning project, it demonstrates advanced JavaScript logic and jQuery DOM manipulation techniques.

## ✨ Features

- **⏱️ Timed Questions**: 15-second limit for each question with visual countdown
- **📊 Instant Feedback**: Immediate results showing correct/incorrect answers
- **🎯 Multiple Categories**: Diverse question topics to test various knowledge areas
- **📱 Responsive Design**: Bootstrap-powered layout that works on all devices
- **🏆 Score Tracking**: Keep track of correct answers throughout the game
- **🔄 Dynamic Content**: jQuery-powered real-time UI updates
- **🎨 Modern UI**: Clean, professional interface with smooth transitions

## 🛠️ Technologies Used

- **HTML5** - Semantic structure and accessibility
- **CSS3** - Custom styling and animations
- **Bootstrap 4** - Responsive grid system and components
- **JavaScript (ES6+)** - Game logic and state management
- **jQuery** - DOM manipulation and event handling
- **GitHub Pages** - Free hosting and deployment

## 🎮 How to Play

1. **Start the Game**: Click the "Start" button to begin the trivia challenge
2. **Answer Questions**: Read each question carefully and select your answer
3. **Beat the Clock**: You have 15 seconds to answer each question
4. **View Results**: After each question, see immediate feedback with correct answers
5. **Complete the Game**: Progress through all questions to see your final score

## 🏗️ Project Structure

```
TriviaGame.index/
├── index.html          # Main game interface
├── assets/
│   ├── css/
│   │   └── style.css   # Custom styles and overrides
│   ├── js/
│   │   └── game.js     # Main game logic and jQuery
│   └── images/         # Game assets and screenshots
├── README.md           # Project documentation
└── .gitignore          # Git configuration
```

## 🔧 Technical Implementation

### Game Logic Features
- **Timer System**: 15-second countdown for each question
- **Question Randomization**: Dynamic question selection and ordering
- **Score Calculation**: Real-time scoring based on correct answers
- **Progress Tracking**: Visual indicators of game progress

### jQuery Usage
- **DOM Manipulation**: Dynamic content updates without page refresh
- **Event Handling**: Click events and timer callbacks
- **Animation Effects**: Smooth transitions between game states
- **AJAX Ready**: Structure prepared for future API integration

## 📥 Installation & Setup

To run this project locally:

1. **Clone the repository**
   ```bash
   git clone https://github.com/zaidfadel89/TriviaGame.index.git
   cd TriviaGame.index
   ```

2. **Open the game**
   ```bash
   # Direct file access
   open index.html
   
   # Or use a local server (recommended)
   python -m http.server 8000
   # Visit: http://localhost:8000
   ```

3. **Start playing!**

## 🎯 Game Screenshots

![Trivia Game Interface](https://user-images.githubusercontent.com/25970156/68170914-3b055480-ff37-11e9-9a0d-5fa0dd7b9bdc.png)

*Clean, modern interface with clear question display and timer*

## 🔧 Customization

### Adding New Questions
Easily expand the question bank by modifying the questions array:

```javascript
const questions = [
  {
    question: "Your new question here?",
    options: ["Option 1", "Option 2", "Option 3", "Option 4"],
    correctAnswer: 0, // Index of correct option
    category: "General Knowledge"
  }
];
```

### Modifying Game Settings
Adjust game parameters in the configuration:

```javascript
const gameConfig = {
  timePerQuestion: 15,    // Seconds for each question
  totalQuestions: 10,     // Number of questions per game
  showResults: true,      // Display answers after each question
  shuffleQuestions: true  // Randomize question order
};
```

### Styling Changes
Customize the appearance using CSS variables:

```css
:root {
  --primary-color: #007bff;
  --success-color: #28a745;
  --danger-color: #dc3545;
  --warning-color: #ffc107;
  --timer-color: #e83e8c;
}
```

## 🚀 Deployment

The game is automatically deployed via GitHub Pages:

1. **Commit your changes**
   ```bash
   git add .
   git commit -m "Update trivia questions"
   git push origin main
   ```

2. **Automatic deployment** to GitHub Pages
3. **Live demo available** at: `https://zaidfadel89.github.io/TriviaGame.index/`

## 🎓 Learning Objectives

This project demonstrates:
- **JavaScript Timing Events**: `setTimeout()` and `setInterval()`
- **jQuery DOM Manipulation**: Dynamic content updates
- **Game State Management**: Tracking scores and progress
- **Event-Driven Programming**: User interactions and callbacks
- **Responsive Design**: Bootstrap integration

## 🤝 Contributing

Contributions are welcome! Here's how you can help improve the game:

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/new-feature`)
3. **Commit your changes** (`git commit -m 'Add new feature'`)
4. **Push to the branch** (`git push origin feature/new-feature`)
5. **Open a Pull Request**

### Suggested Enhancements
- Add multiple difficulty levels
- Implement question categories
- Create a high score leaderboard
- Add sound effects and music
- Include image-based questions
- Add multiplayer functionality
- Integrate with trivia APIs

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🐛 Bug Reports & Issues

Encountered a problem? Please [open an issue](https://github.com/zaidfadel89/TriviaGame.index/issues) with:
- Detailed description of the issue
- Steps to reproduce
- Browser and device information
- Screenshots if applicable

## 📞 Contact & Support

- **Developer**: Zaid Fadel
- **GitHub**: [zaidfadel89](https://github.com/zaidfadel89)
- **Project Repository**: [https://github.com/zaidfadel89/TriviaGame.index](https://github.com/zaidfadel89/TriviaGame.index)
- **Live Demo**: [https://zaidfadel89.github.io/TriviaGame.index/](https://zaidfadel89.github.io/TriviaGame.index/)

## 🙏 Acknowledgments

- Bootstrap team for the responsive framework
- jQuery community for the powerful library
- All contributors and testers who helped improve the game
- Inspired by popular trivia and quiz applications

---

⭐ **Enjoying the Trivia Game? Give it a star on GitHub to support further development!** ⭐

**Test your knowledge and challenge your friends with this engaging trivia experience!** 🧠🎉
