# To-Do List Application

A beautiful, fully-functional To-Do List application built with vanilla HTML, CSS, and JavaScript.

## Features

- ✅ **Add Tasks** - Create new tasks with a simple input field
- ✅ **Mark Complete** - Click checkboxes to toggle task completion status
- ✅ **Delete Tasks** - Remove individual tasks with the delete button
- ✅ **Clear Completed** - Bulk remove all completed tasks
- ✅ **Clear All** - Remove all tasks at once
- ✅ **Task Statistics** - View total, completed, and pending task counts
- ✅ **Local Storage** - Tasks persist across page refreshes
- ✅ **Responsive Design** - Works beautifully on mobile and desktop
- ✅ **Smooth Animations** - Modern UI with slide-in effects and transitions
- ✅ **Keyboard Support** - Press Enter to add tasks quickly
- ✅ **Input Validation** - Prevents adding empty tasks

## Getting Started

### Option 1: Open Directly
Simply open `index.html` in your web browser.

### Option 2: Using a Local Server
For the best experience, use a local web server:

```bash
# Using Python 3
python3 -m http.server 8080

# Using Node.js (http-server package)
npx http-server -p 8080

# Using PHP
php -S localhost:8080
```

Then navigate to `http://localhost:8080/index.html`

## How to Use

1. **Add a Task**: Type your task in the input field and click "Add Task" or press Enter
2. **Complete a Task**: Click the checkbox next to a task to mark it as complete
3. **Delete a Task**: Click the red "Delete" button to remove a task
4. **Clear Completed**: Click the "Clear Completed" button to remove all completed tasks
5. **Clear All**: Click the "Clear All" button to remove all tasks

## File Structure

```
.
├── index.html      # Main HTML structure
├── styles.css      # All styling and animations
├── app.js          # Application logic and functionality
└── README.md       # Project documentation
```

## Technical Details

### Technologies Used
- **HTML5** - Semantic markup with accessibility attributes
- **CSS3** - Modern styling with gradients, flexbox, and animations
- **JavaScript (ES6+)** - Class-based architecture with localStorage API

### Browser Compatibility
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

### Local Storage
Tasks are automatically saved to browser localStorage under the key `todoTasks`. The data structure:

```javascript
[
  {
    id: 1234567890,
    text: "Task description",
    completed: false,
    createdAt: "2/5/2026, 5:12:04 AM"
  }
]
```

## Customization

### Colors
Edit `styles.css` to change the color scheme:
- Background gradient: `.667eea` and `#764ba2`
- Buttons: Various colors throughout the CSS file

### Animations
Adjust animation timing in `styles.css`:
- `@keyframes slideIn` - Controls task entry animation
- `transition` properties - Controls hover and state change animations

## License

This is a sample project for educational purposes.
