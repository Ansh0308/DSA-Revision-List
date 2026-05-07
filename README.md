# 📚 DSA Revision - Master Data Structures & Algorithms

A beautiful, interactive web application to track and master Data Structures and Algorithms from Basic to Advanced levels. Built with pure HTML, CSS, and JavaScript with smooth animations and modern UI design.

![DSA Revision](https://img.shields.io/badge/Status-Active-brightgreen) ![License](https://img.shields.io/badge/License-MIT-blue) ![Version](https://img.shields.io/badge/Version-2.0-orange)

---

## ✨ Features

### 🎯 Core Functionality
- **Comprehensive DSA Questions**: 674 pre-loaded questions from `DSA_Combined_Sheet.xlsx` covering 13 major data structure and algorithm topics
- **Progress Tracking**: Real-time progress visualization with animated progress bars
- **Topic Organization**: Questions organized by data structure/topic with expandable sections
- **Difficulty Levels**: Questions categorized as Basic, Easy, Medium, and Hard
- **Persistent Storage**: All progress and custom questions saved to browser's localStorage

### 🔍 Advanced Filtering & Sorting
- **Multi-level Sorting**:
  - Sort by Topic (A-Z or Z-A)
  - Sort by Difficulty (Basic → Hard or reverse)
  - Sort by Question Name (A-Z or Z-A)
  - Sort by Progress (Completed questions first)

- **Smart Filtering**:
  - Search by question name, algorithm, or topic
  - Filter by difficulty level with toggle buttons
  - Show favorites only option
  - Visual filter tags showing active filters
  - Combine multiple filters seamlessly

### ⭐ Favorites System
- Star/favorite important questions for quick access
- View only favorited questions with one click
- Persistent favorites across sessions
- Visual indicators for favorited items

### ➕ Custom Questions
- Add your own DSA questions and algorithms
- Specify topic, difficulty, and description
- Custom questions saved to localStorage
- Seamlessly integrated with existing questions

### 📊 Statistics Dashboard
- **Overall Progress**: Completed vs Total questions
- **Topics Covered**: Total number of data structure topics
- **Completion Rate**: Percentage of questions completed
- **Favorites Count**: Number of starred questions
- **Real-time Updates**: Stats update instantly as you progress

### 🎨 Beautiful UI/UX
- **Dark Theme**: Eye-friendly dark mode with gradient accents
- **Smooth Animations**: 
  - Slide-in animations for content
  - Fade-in effects for modals
  - Hover effects on interactive elements
  - Rotating favorite buttons
  - Animated progress bars
- **Responsive Design**: Works perfectly on mobile, tablet, and desktop
- **Interactive Elements**: Smooth transitions and visual feedback on all interactions
- **Gradient Accents**: Blue and purple gradient theme throughout

---

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No installation or dependencies required!

### Installation

1. **Download the files**:
   - `index.html` - Main application file
   - `DSA_Combined_Sheet.xlsx` - Question database

2. **Place files in the same directory**

3. **Open in browser**:
   \`\`\`bash
   # Simply open the HTML file in your browser
   # Or use a local server (recommended)
   python -m http.server 8000
   # Then visit http://localhost:8000
   \`\`\`

---

## 📖 How to Use

### Viewing Questions
1. Questions are organized by data structure/topic
2. Click on any topic to expand and see all questions
3. Each question shows:
   - Problem name
   - Algorithm/technique description
   - Difficulty level (color-coded)
   - Checkbox to mark as completed

### Tracking Progress
1. **Check off completed questions** by clicking the checkbox
2. **Watch your progress update** in real-time:
   - Overall progress bar
   - Topic-specific progress
   - Completion percentage
   - Stats dashboard

### Searching & Filtering
1. **Search**: Type in the search box to find questions by name or algorithm
2. **Sort**: Choose a sorting option from the dropdown:
   - By topic (alphabetical)
   - By difficulty level
   - By question name
   - By progress (completed first)
3. **Filter by Difficulty**: Click difficulty buttons (Basic, Easy, Medium, Hard)
4. **Show Favorites Only**: Check the checkbox to see only starred questions
5. **View Active Filters**: See all active filters as tags below the controls

### Using Favorites
1. **Star a question**: Click the star icon (☆) next to any question
2. **Starred questions**: Show as filled stars (⭐) with a golden glow
3. **Quick access**: Check "Show Favorites Only" to see only your starred questions

### Adding Custom Questions
1. **Click the floating "+" button** in the bottom-right corner
2. **Fill in the form**:
   - Select or type a topic/data structure
   - Enter the question name
   - Choose difficulty level
   - Describe the algorithm/technique
3. **Click "Add Question"** to save
4. Your custom questions are saved and appear with all other questions

### Statistics
- **Overall Progress**: Shows completed/total questions
- **Topics Covered**: Total number of unique topics
- **Completion Rate**: Percentage of all questions completed
- **Favorites**: Number of starred questions

---

## 🎨 Design & Animations

### Color Scheme
- **Primary**: Blue (#3b82f6) with purple accents (#8b5cf6)
- **Background**: Dark slate (#0f172a, #1a1f3a)
- **Text**: Light gray (#e2e8f0) for readability
- **Difficulty Colors**:
  - Basic: Emerald (#10b981)
  - Easy: Blue (#3b82f6)
  - Medium: Amber (#f59e0b)
  - Hard: Red (#ef4444)

### Animations
- **Slide-in**: Content slides in from top/bottom on load
- **Fade-in**: Modals and overlays fade in smoothly
- **Hover Effects**: Cards lift and glow on hover
- **Progress Bar**: Smooth width transitions
- **Checkboxes**: Animated check mark appearance
- **Buttons**: Scale and shadow effects on interaction

---

## 💾 Data Storage

### localStorage Keys
- `dsa_todo_*`: Individual question completion states
- `dsa_custom_problems`: Array of custom questions added by user
- `dsa_favorites`: Array of favorited question IDs

### Data Persistence
- All progress is automatically saved to browser storage
- Custom questions persist across sessions
- Favorites are remembered even after closing the browser
- Clear browser data to reset progress

---

## 📊 Excel Format

The `DSA_Combined_Sheet.xlsx` workbook is loaded directly by the app. Each worksheet is scanned, so you can keep one combined tab or split problems across multiple tabs. Rows should use these columns:

\`\`\`
Topic,Difficulty,Problem Name
Arrays & Matrix,Easy,Pascal's Triangle I
Linked List,Medium,Reverse Linked List
...
\`\`\`

---

## 🔧 Customization

### Adding More Questions
1. Edit the Excel workbook and add new rows
2. Refresh the browser to load new questions
3. Or use the "Add Question" modal for quick additions

### Changing Colors
Edit the CSS variables in the `<style>` section:
\`\`\`css
/* Primary color */
#3b82f6 → Your color

/* Background */
#0f172a → Your color

/* Accent */
#8b5cf6 → Your color
\`\`\`

### Modifying Animations
Adjust animation durations in the CSS:
\`\`\`css
@keyframes slideInDown {
    /* Modify timing here */
}
\`\`\`

---

## 🌟 Tips & Tricks

1. **Organize by Difficulty**: Sort by difficulty to focus on specific levels
2. **Use Favorites**: Star important or challenging questions for quick review
3. **Search Efficiently**: Use keywords from algorithm names to find related questions
4. **Track Progress**: Check the stats dashboard to see your learning journey
5. **Custom Topics**: Add your own topics and questions for personalized learning
6. **Mobile Friendly**: Use on mobile devices for on-the-go learning

---

## 🐛 Troubleshooting

### Questions not loading?
- Ensure `DSA_Combined_Sheet.xlsx` is in the same directory as HTML
- Check browser console for errors (F12)
- Try refreshing the page

### Progress not saving?
- Check if localStorage is enabled in browser settings
- Clear browser cache and try again
- Some private/incognito modes disable localStorage

### Animations not smooth?
- Update your browser to the latest version
- Disable browser extensions that might interfere
- Check system performance

---

## 📱 Browser Support

- ✅ Chrome/Chromium (Latest)
- ✅ Firefox (Latest)
- ✅ Safari (Latest)
- ✅ Edge (Latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

---

## 🎓 Learning Path Recommendation

1. **Start with Basic**: Master fundamental concepts
2. **Progress to Easy**: Build confidence with simple problems
3. **Challenge with Medium**: Develop problem-solving skills
4. **Master Hard**: Tackle complex algorithms
5. **Use Favorites**: Revisit challenging questions regularly

---

## 📝 Features Roadmap

- [ ] Export progress as PDF
- [ ] Dark/Light theme toggle
- [ ] Time tracking for each question
- [ ] Difficulty progression suggestions
- [ ] Community question sharing
- [ ] Spaced repetition algorithm
- [ ] Video tutorial links
- [ ] Code snippet storage

---

## 🤝 Contributing

Have suggestions or found a bug? Feel free to:
1. Add custom questions using the app
2. Share your learning progress
3. Suggest new features

---

## 📄 License

This project is open source and available under the MIT License.

---

## 🙏 Acknowledgments

- Built with pure HTML, CSS, and JavaScript
- Inspired by popular DSA learning platforms
- Designed for students and professionals learning data structures

---

## 📞 Support

For issues or questions:
1. Check the Troubleshooting section
2. Review the How to Use guide
3. Check browser console for error messages

---

## 🎯 Quick Start Checklist

- [ ] Download both files (HTML and Excel workbook)
- [ ] Place them in the same folder
- [ ] Open HTML file in browser
- [ ] Start checking off completed questions
- [ ] Add custom questions as needed
- [ ] Use filters and sorting to organize
- [ ] Track your progress with the stats dashboard

---

**Happy Learning! 🚀**

*Master DSA one question at a time with beautiful animations and smooth interactions.*
