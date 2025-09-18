# Daily Todo List with Persistence

A beautiful, modern daily todo list application with local storage persistence built with vanilla HTML, CSS, and JavaScript.

## Features

- ✅ **Daily organization** - Each day has its own todo list
- ✅ **Date navigation** - Navigate between days with arrow buttons
- ✅ **Today button** - Quick return to today's date
- ✅ Add new todos for specific days
- ✅ Mark todos as complete/incomplete
- ✅ Delete todos
- ✅ Filter todos (All, Active, Completed) per day
- ✅ Persistent storage using localStorage
- ✅ Modern, responsive design
- ✅ Smooth animations and transitions
- ✅ Statistics display per day

## How to Use

1. Open `index.html` in your web browser
2. **Navigate dates**: Use ← → arrows to move between days, or click "Dzisiaj" to return to today
3. **Add todos**: Type a todo item in the input field and press Enter or click "Add"
4. **Complete todos**: Click the checkbox to mark todos as complete
5. **Delete todos**: Hover over a todo item to see the delete button (×)
6. **Filter todos**: Use the filter buttons to view All, Active, or Completed todos for the current day
7. **Automatic saving**: Your todos are automatically saved to your browser's local storage per day

## Features in Detail

### Daily Organization
- Each day has its own separate todo list
- Navigate between days using arrow buttons
- Quick "Dzisiaj" button to return to current date
- Polish date formatting for better readability

### Persistence
- All todos are automatically saved to localStorage per day
- Data persists between browser sessions
- No server required - everything runs locally
- Each day's todos are stored separately

### Filtering
- **All**: Shows all todos for the current day
- **Active**: Shows only incomplete todos for the current day
- **Completed**: Shows only completed todos for the current day

### Statistics
- Displays total number of todos for the current day
- Shows count of completed todos for the current day

### Design
- Modern gradient design
- Responsive layout
- Smooth animations
- Clean, intuitive interface

## Technical Details

- Pure HTML, CSS, and JavaScript (no frameworks)
- Uses localStorage for data persistence
- Responsive design that works on desktop and mobile
- Modern CSS features (gradients, animations, flexbox)

## Browser Compatibility

Works in all modern browsers that support:
- localStorage
- CSS Grid/Flexbox
- ES6+ JavaScript features

## File Structure

```
todo-list/
├── index.html    # Main application file
└── README.md     # This file
```

Simply open `index.html` in any modern web browser to start using the todo list!