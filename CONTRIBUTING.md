# 🤝 Contributing to VIDHUR AI Chatbot

First off, **thank you** for considering contributing to VIDHUR AI! 🎉 

It's people like you that make open source such a fantastic community. Whether you're fixing a bug, adding a feature, improving documentation, or just suggesting ideas, every contribution matters!

---

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Pull Request Process](#pull-request-process)
- [Coding Standards](#coding-standards)
- [Commit Message Guidelines](#commit-message-guidelines)
- [Issue Labels](#issue-labels)
- [Need Help?](#need-help)

---

## 📜 Code of Conduct

This project and everyone participating in it is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to the project maintainers.

---

## 🌟 How Can I Contribute?

### 🐛 Reporting Bugs

Found a bug? Help us fix it!

**Before submitting a bug report:**
- Check the [existing issues](https://github.com/amolrakhA2129/Enquiry-Chatbot/issues) to avoid duplicates
- Try to reproduce the bug to confirm it's consistent
- Collect relevant information (browser version, error messages, screenshots)

**How to submit a good bug report:**
1. Use a clear, descriptive title
2. Describe the exact steps to reproduce the problem
3. Explain what you expected to happen vs. what actually happened
4. Include screenshots or error messages if applicable
5. Mention your browser, OS, and any relevant environment details

### ✨ Suggesting Features

Have an idea to make the chatbot better?

**Before suggesting a feature:**
- Check if the feature has already been suggested
- Consider if it aligns with the project's goals
- Think about how it would benefit most users

**How to submit a feature request:**
1. Use a clear, descriptive title starting with "Feature Request:"
2. Explain the problem your feature would solve
3. Describe your proposed solution in detail
4. Provide examples or mockups if possible
5. Discuss alternative solutions you've considered

### 📝 Improving Documentation

Documentation is crucial! You can help by:
- Fixing typos or grammatical errors
- Adding missing information
- Creating tutorials or examples
- Improving clarity and readability
- Translating documentation

### 🎨 Enhancing UI/UX

Design contributions are welcome:
- Improve the visual design
- Enhance user experience
- Optimize responsive layouts
- Add animations or transitions
- Improve accessibility

---

## 🚀 Getting Started

Ready to contribute? Here's how to set up the project for local development:

### 1️⃣ Fork the Repository

Click the "Fork" button at the top right of the [repository page](https://github.com/amolrakhA2129/Enquiry-Chatbot) to create your own copy.

### 2️⃣ Clone Your Fork

```bash
# Clone your forked repository
git clone https://github.com/YOUR-USERNAME/Enquiry-Chatbot.git

# Navigate into the project directory
cd Enquiry-Chatbot
```

### 3️⃣ Set Up Remote Tracking

```bash
# Add the original repository as "upstream"
git remote add upstream https://github.com/amolrakhA2129/Enquiry-Chatbot.git

# Verify the remotes
git remote -v
```

### 4️⃣ Configure the Project

1. Get a free Groq API key from [console.groq.com](https://console.groq.com/)
2. Open `chatbot.js` and add your API key:
   ```javascript
   const GROQ_API_KEY = "your_api_key_here";
   ```
3. Open `index.html` in your browser or use a local server

### 5️⃣ Create a Branch

```bash
# Make sure you're on the main branch
git checkout main

# Pull the latest changes from upstream
git pull upstream main

# Create a new branch for your contribution
git checkout -b feature/your-feature-name
```

**Branch naming conventions:**
- `feature/add-new-college-data` - for new features
- `bugfix/fix-chat-loading-issue` - for bug fixes
- `docs/update-readme` - for documentation
- `style/improve-button-design` - for UI/styling
- `refactor/optimize-api-calls` - for code improvements

---

## 💻 Development Workflow

### Making Changes

1. **Write clean, readable code** following our [coding standards](#coding-standards)
2. **Test your changes** thoroughly in multiple browsers
3. **Keep changes focused** - one feature/fix per pull request
4. **Update documentation** if your changes affect how users interact with the project
5. **Add comments** to explain complex logic

### Testing Your Changes

Before submitting:
- ✅ Open `index.html` in multiple browsers (Chrome, Firefox, Safari, Edge)
- ✅ Test on mobile devices or using browser dev tools
- ✅ Verify the chatbot responds correctly
- ✅ Check that no console errors appear
- ✅ Ensure all existing features still work
- ✅ Validate your HTML/CSS (use W3C validators)

---

## 📤 Pull Request Process

### Before Submitting

1. **Update your branch** with the latest changes:
   ```bash
   git checkout main
   git pull upstream main
   git checkout feature/your-feature-name
   git merge main
   ```

2. **Commit your changes** with a descriptive message:
   ```bash
   git add .
   git commit -m "Add: Implement college comparison feature"
   ```

3. **Push to your fork**:
   ```bash
   git push origin feature/your-feature-name
   ```

### Creating the Pull Request

1. Go to your fork on GitHub
2. Click "Compare & pull request"
3. **Fill out the PR template** with:
   - Clear title describing the change
   - Detailed description of what you changed and why
   - Reference any related issues (e.g., "Fixes #123")
   - Screenshots for UI changes
   - Testing steps you performed

4. **Submit the pull request** to the `main` branch of the original repository

### After Submission

- Be responsive to feedback and questions
- Make requested changes if needed
- Be patient - reviews may take a few days
- Celebrate when your PR is merged! 🎉

### PR Review Criteria

Your PR will be reviewed for:
- ✅ Code quality and readability
- ✅ Adherence to coding standards
- ✅ Functionality and testing
- ✅ Documentation updates
- ✅ No breaking changes (unless discussed)
- ✅ Commit message quality

---

## 📏 Coding Standards

### HTML
- Use semantic HTML5 elements
- Maintain proper indentation (2 spaces)
- Add meaningful `alt` attributes to images
- Use lowercase for tags and attributes
- Close all tags properly

```html
<!-- Good -->
<button class="chat-button" aria-label="Open chatbot">
  <i class="ri-chat-3-line"></i>
</button>

<!-- Avoid -->
<button class=chat-button><i class=ri-chat-3-line></i></button>
```

### CSS
- Use meaningful class names (BEM methodology preferred)
- Group related properties together
- Use CSS custom properties for colors and repeated values
- Add comments for complex selectors
- Maintain consistent indentation (2 spaces)

```css
/* Good */
.chat-message {
  padding: 12px 16px;
  border-radius: 8px;
  background-color: var(--message-bg);
  margin-bottom: 8px;
}

/* Avoid */
.chat-message{padding:12px 16px;border-radius:8px;background-color:#f0f0f0;}
```

### JavaScript
- Use modern ES6+ syntax
- Use `const` and `let` instead of `var`
- Write descriptive variable and function names
- Add JSDoc comments for functions
- Handle errors gracefully
- Keep functions small and focused

```javascript
// Good
/**
 * Sends a message to the AI chatbot
 * @param {string} message - The user's message
 * @returns {Promise<string>} The AI's response
 */
async function sendMessageToAI(message) {
  try {
    const response = await fetchAIResponse(message);
    return response;
  } catch (error) {
    console.error('Error sending message:', error);
    throw error;
  }
}

// Avoid
async function send(msg) {
  return await fetch(msg)
}
```

### General Best Practices
- 📝 Write self-documenting code
- 🔒 Never commit API keys or sensitive data
- ♻️ Follow DRY (Don't Repeat Yourself) principle
- 🧪 Test edge cases
- ♿ Consider accessibility (ARIA labels, keyboard navigation)
- 📱 Ensure responsive design
- 🌐 Support multiple browsers

---

## 📝 Commit Message Guidelines

Write clear, descriptive commit messages following this format:

```
Type: Brief summary (50 characters or less)

Detailed explanation of the changes (if needed).
Explain what and why, not how.

Fixes #123
```

### Commit Types
- `Add:` - New feature or functionality
- `Fix:` - Bug fix
- `Update:` - Update existing feature
- `Refactor:` - Code refactoring
- `Style:` - Formatting, missing semicolons, etc.
- `Docs:` - Documentation changes
- `Test:` - Adding or updating tests
- `Chore:` - Maintenance tasks

### Examples

```bash
# Good commit messages
git commit -m "Add: Multilingual support for Spanish"
git commit -m "Fix: Chat input not clearing after send"
git commit -m "Docs: Update installation instructions"
git commit -m "Style: Improve mobile responsiveness"

# Avoid
git commit -m "fixed stuff"
git commit -m "updates"
git commit -m "asdfasdf"
```

---

## 🏷️ Issue Labels

We use labels to organize and prioritize issues:

| Label | Description |
|-------|-------------|
| `good first issue` | Perfect for newcomers - easy to implement |
| `hacktoberfest` | Eligible for Hacktoberfest contributions |
| `help wanted` | Extra attention needed - jump in! |
| `bug` | Something isn't working correctly |
| `enhancement` | New feature or improvement request |
| `documentation` | Documentation improvements needed |
| `design` | UI/UX related issues |
| `accessibility` | Accessibility improvements |
| `performance` | Performance optimization needed |
| `question` | Further information requested |
| `wontfix` | Won't be addressed |
| `duplicate` | Issue already exists |
| `invalid` | Not a valid contribution |

---

## ❓ Need Help?

Stuck? Don't worry, we're here to help!

- 💬 **Ask in Issues**: Comment on an issue if you need clarification
- 🗨️ **GitHub Discussions**: Start a discussion for general questions
- 📧 **Contact Maintainers**: Reach out to the project maintainers
- 📚 **Read the Docs**: Check the documentation and README

**Remember**: There are no stupid questions! Everyone was a beginner once. 🌱

---

## 🎓 First-Time Contributors

New to open source? Welcome! 🎉

Here are some resources to help you get started:
- [First Contributions](https://github.com/firstcontributions/first-contributions)
- [How to Contribute to Open Source](https://opensource.guide/how-to-contribute/)
- [GitHub Flow Guide](https://guides.github.com/introduction/flow/)
- [Hacktoberfest Participation Guide](https://hacktoberfest.com/participation/)

---

## 🙏 Recognition

All contributors will be:
- Listed in our README
- Mentioned in release notes
- Celebrated in the community! 🎉

---

## 📄 License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

<div align="center">

**Thank you for making VIDHUR AI better! 🚀**

Every contribution, no matter how small, makes a difference.

Happy Coding! 💻 Happy Hacktoberfest! 🎃

</div>
