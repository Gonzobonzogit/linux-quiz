# 🐧 Linux OS Timed Quiz

An interactive, browser-based timed quiz application designed to test knowledge of essential Linux command-line operations. Built with vanilla JavaScript and Bootstrap 5, this quiz features a responsive design, real-time scoring, and a countdown timer that adds urgency to the learning experience.

## 📋 Features

- **10 Linux Command Questions**: Covers fundamental Linux terminal commands including file operations, directory navigation, permissions, and process management
- **60-Second Countdown Timer**: Visual progress bar that changes color based on remaining time (green → yellow → red)
- **Real-Time Scoring**: Instant feedback on correct/incorrect answers with visual indicators
- **Skip Functionality**: Option to skip difficult questions and move forward
- **Responsive Design**: Fully mobile-friendly interface using Bootstrap 5
- **Results Modal**: Displays final score and remaining time upon quiz completion
- **Restart Capability**: Quick restart to retake the quiz and improve your score
- **Clean UI**: Modern glassmorphism design with smooth animations

## 🚀 Technologies Used

- **HTML5**: Semantic markup structure
- **CSS3**: Custom styling with glassmorphism effects
- **JavaScript (ES6+)**: Core quiz logic using IIFE pattern
- **Bootstrap 5.3.3**: Responsive grid system and UI components
- **Bootstrap Modal**: Results display
- **CSS Custom Properties**: Theming and design consistency

## 📂 Project Structure

```
linux-quiz/
├── index.html              # Main HTML structure
├── assets/
│   ├── css/
│   │   └── style.css      # Custom styles and theme
│   └── js/
│       └── script.js      # Quiz application logic
└── README.md              # This file
```

## 🛠 Installation & Setup

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No server required - runs entirely in the browser

### Steps

1. **Clone or Download** the project files to your local machine

2. **Open the Quiz**:
   ```bash
   # Navigate to the project directory
   cd linux-quiz

   # Open in browser (Linux/Mac)
   open index.html

   # Or simply double-click index.html in your file explorer
   ```

3. **Start Learning!** The quiz begins automatically when the page loads

## 🎮 How to Use

1. **Read the Question**: Each question appears at the top of the quiz card
2. **Select Your Answer**: Click one of the multiple-choice buttons (A, B, or C)
3. **Get Instant Feedback**: Green badge for correct, red badge for incorrect
4. **Watch the Timer**: Keep an eye on the countdown and progress bar
5. **Skip if Needed**: Use the "Skip" button to move to the next question
6. **View Results**: Modal popup shows your final score when quiz completes
7. **Restart**: Click "Restart" to try again and improve your score

## 📚 Quiz Topics Covered

The quiz tests knowledge in these Linux command areas:

- File listing (`ls`)
- Directory navigation (`cd`)
- Path display (`pwd`)
- Directory creation (`mkdir`)
- File removal (`rm`)
- File viewing (`cat`)
- Permission management (`chmod`)
- Process monitoring (`ps`)
- Privilege escalation (`sudo`)
- File copying (`cp`)

## 🎨 Customization

### Adding More Questions

Edit `assets/js/script.js` and modify the `questions` array:

```javascript
const questions = [
  {
    q: 'Your question text?',
    choices: ['Option A', 'Option B', 'Option C'],
    answer: 0  // Index of correct answer (0, 1, or 2)
  },
  // Add more questions here
];
```

### Adjusting Time Limit

Change the initial `timeLeft` value in `script.js`:

```javascript
let timeLeft = 60;  // Change to desired seconds
```

### Modifying Styles

Edit `assets/css/style.css` to customize:
- Color scheme
- Typography
- Button styles
- Card design
- Animations

### Changing Quiz Title/Theme

Update the header in `index.html`:

```html
<h1 class="h3 m-0">🐧 Linux OS Quiz</h1>
<span class="badge bg-light text-dark">Linux Commands</span>
```

## 🔧 Technical Details

### JavaScript Architecture

- **IIFE Pattern**: Encapsulates all logic to avoid global namespace pollution
- **State Management**: Uses simple variables for quiz state (current question, score, time)
- **Event-Driven**: Leverages addEventListener for user interactions
- **DOM Manipulation**: Direct DOM API usage for performance
- **Bootstrap Integration**: Native Bootstrap 5 Modal component

### Key Functions

- `render()`: Updates UI with current question and state
- `handleChoice(isCorrect)`: Processes user answer selection
- `tick()`: Decrements timer and updates progress bar
- `startTimer()`: Initializes countdown interval
- `endQuiz()`: Stops timer and displays results modal
- `restart()`: Resets quiz to initial state

### Accessibility Features

- Semantic HTML structure
- ARIA labels on progress bar
- Focus management (first choice button auto-focused)
- Keyboard navigation support
- Live region for quiz updates (`aria-live="polite"`)

## 🐛 Troubleshooting

### Quiz doesn't start
- Check browser console for JavaScript errors
- Ensure Bootstrap CDN is accessible
- Verify `script.js` is loading (check Network tab in DevTools)

### Timer not counting down
- Confirm `startTimer()` is called on initialization
- Check that `timerId` interval is being set correctly

### Questions not displaying
- Verify `questions` array has valid data
- Ensure `render()` function is executing
- Check element IDs match between HTML and JavaScript

### Modal not appearing
- Confirm Bootstrap JavaScript is loaded
- Verify Modal initialization on DOMContentLoaded
- Check that `resultModal` object is properly instantiated

## 📈 Future Enhancements

Potential features for future versions:

- Difficulty levels (Easy, Medium, Hard)
- Question categories (File Operations, Networking, Permissions, etc.)
- High score tracking with localStorage
- Explanation tooltips for each answer
- Time penalties for incorrect answers
- Randomized question order
- Sound effects and enhanced animations
- Dark/light theme toggle
- Export results as PDF or share on social media

## 👨‍💻evelopment

Built as part of a Full Stack Development Bootcamp challenge focusing on:
- Web APIs (DOM manipulation, timers, events)
- Vanilla JavaScript fundamentals
- Responsive design principles
- User experience optimization

## 📄 License

This project is open source and available for educational purposes.

## 🙏 Acknowledgments

- Bootstrap team for the excellent CSS framework
- Linux community for command-line wisdom
- Code Academy Bootcamp for the project foundation
- Roger Le
- Nazia


---

