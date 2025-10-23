# 🎓 VIDHUR AI - Engineering College Enquiry Chatbot

[![Hacktoberfest 2025](https://img.shields.io/badge/Hacktoberfest-2025-blueviolet.svg)](https://hacktoberfest.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Made with Love](https://img.shields.io/badge/Made%20with-❤️-red.svg)](https://github.com/amolrakhA2129/Enquiry-Chatbot)

Demo link of this project: https://vidhur.netlify.app/

> **An AI-powered intelligent chatbot to help students and parents explore engineering colleges in Pune, Maharashtra.** Get instant answers about admissions, fees, placements, courses, and more!

![Chatbot Demo](https://img.shields.io/badge/Status-Active-success)

---

## 🌟 About This Project

VIDHUR AI is a smart, multilingual chatbot designed to simplify the college selection process for aspiring engineering students. Powered by advanced AI (Groq's LLaMA models), it provides accurate, up-to-date information about:

- 🏛️ Top engineering colleges in Pune (COEP, PICT, VIT, MIT, and more)
- 📚 Course details, eligibility, and admission processes
- 💰 Fee structures and scholarship opportunities
- 🎯 Placement records and career prospects
- 🏠 Hostel facilities and campus life
- 📝 Entrance exam information (JEE, MHT-CET)

### ✨ Key Features

- 🤖 **AI-Powered Responses**: Leverages Groq API with LLaMA 3.1 for intelligent conversations
- 🌐 **Multilingual Support**: Communicate in English, Hindi, and Marathi
- 🌙 **Dark/Light Mode Toggle**: Switch between themes for comfortable viewing in any lighting condition
- 📱 **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- 💬 **Conversational Interface**: Natural, friendly chat experience
- 📊 **Structured Data**: Tables and formatted responses for easy understanding
- 🎨 **Modern UI**: Clean, intuitive interface with smooth animations

---

## 🎃 Hacktoberfest 2025 Participation

**This project is proudly participating in Hacktoberfest 2025!** 🎉

We welcome contributions from developers of all skill levels. Whether you're a first-time contributor or an experienced developer, there's something for everyone!

### 🏷️ How to Contribute for Hacktoberfest

1. Look for issues labeled `hacktoberfest`, `good first issue`, or `help wanted`
2. Follow our [Contributing Guidelines](CONTRIBUTING.md)
3. Make meaningful contributions (quality over quantity!)
4. Submit your pull request and wait for review

**Note**: Spammy PRs will be marked as `invalid` and won't count toward Hacktoberfest.

---

## 🚀 Quick Start

### Prerequisites

Before you begin, ensure you have:
- A modern web browser (Chrome, Firefox, Safari, or Edge)
- A Groq API key (free - [Get yours here](https://console.groq.com/))
- Basic knowledge of HTML, CSS, and JavaScript (for contributors)

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/amolrakhA2129/Enquiry-Chatbot.git
   cd Enquiry-Chatbot
   ```

2. **Get your Groq API Key**
   - Visit [Groq Console](https://console.groq.com/)
   - Sign up for a free account (no credit card required)
   - Navigate to the API Keys section
   - Create a new API key

3. **Configure the chatbot**
   - Open `chatbot.js` in your text editor
   - Find line 2: `const GROQ_API_KEY = "YOUR_API_KEY";`
   - Replace `"YOUR_API_KEY"` with your actual Groq API key
   - Save the file

4. **Launch the chatbot**
   - **Option A**: Double-click `index.html` to open in your browser
   - **Option B**: Use a local server:
     ```bash
     # If you have Python installed
     python -m http.server 8000
     # Then open http://localhost:8000 in your browser
     ```
   - **Option C**: Use the provided batch file (Windows):
     ```bash
     start-server.bat
     ```

5. **Start chatting!**
   - Click the chat icon to open the chatbot
   - Ask questions about engineering colleges in Pune
   - Enjoy your AI-powered college advisor! 🎓

### 🌙 Dark Mode Feature

VIDHUR AI now includes a **Dark/Light Mode toggle** for enhanced user experience:

- **Toggle Theme**: Click the moon/sun icon (🌙/☀️) in the top-right corner of the navbar
- **Automatic Persistence**: Your theme preference is automatically saved and restored on future visits
- **System-Friendly**: Dark mode reduces eye strain in low-light environments
- **Smooth Transitions**: All UI elements smoothly transition between themes

**How to use:**
1. Look for the theme toggle button in the navigation bar (moon icon for dark mode, sun icon for light mode)
2. Click the button to instantly switch between light and dark themes
3. Your preference will be remembered for all future sessions

---

## 📁 Project Structure

```
Enquiry-Chatbot/
├── index.html              # Main chatbot interface
├── style.css               # Styling and animations
├── chatbot.js              # Core chatbot logic and AI integration
├── config.js               # Configuration settings
├── documentation.html      # Project documentation page
├── test-server.html        # Testing utilities
├── generate_documentation.bat  # Auto-generate docs (Windows)
├── generate_pdf.py         # Convert docs to PDF
├── requirements.txt        # Python dependencies
├── README.md               # You are here!
├── CONTRIBUTING.md         # Contribution guidelines
├── CODE_OF_CONDUCT.md      # Community standards
└── LICENSE                 # MIT License
```

---

## 🛠️ Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **AI/ML**: Groq API (LLaMA 3.1 Model)
- **Libraries**: 
  - Marked.js (Markdown parsing)
  - Remix Icon (Icons)
  - LDRS (Loading animations)
- **Documentation**: Python (ReportLab for PDF generation)

---

## 🤝 Contributing

We love contributions! ❤️ Whether it's:
- 🐛 Bug fixes
- ✨ New features
- 📝 Documentation improvements
- 🎨 UI/UX enhancements
- 🌐 Translations
- ♿ Accessibility improvements

Please read our [**Contributing Guidelines**](CONTRIBUTING.md) before submitting a pull request.

### Good First Issues

New to open source? Look for issues tagged with `good first issue` - these are perfect for beginners!

---

## 📝 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- Thanks to [Groq](https://groq.com/) for providing free, high-speed AI inference
- Inspired by the need to simplify college admissions for students
- Built with ❤️ for the open source community

---

## 📞 Contact & Support

- **Repository**: [github.com/amolrakhA2129/Enquiry-Chatbot](https://github.com/amolrakhA2129/Enquiry-Chatbot)
- **Issues**: [Report a bug or request a feature](https://github.com/amolrakhA2129/Enquiry-Chatbot/issues)
- **Discussions**: Share ideas and ask questions in [GitHub Discussions](https://github.com/amolrakhA2129/Enquiry-Chatbot/discussions)

---

## 🌟 Star This Repository!

If you find this project helpful, please consider giving it a ⭐ on GitHub. It helps others discover the project and motivates us to keep improving!

---

<div align="center">

**Happy Coding! 🚀 Happy Hacktoberfest! 🎃**

Made with ❤️ by [Amol Rakh](https://github.com/amolrakhA2129) and [contributors](https://github.com/amolrakhA2129/Enquiry-Chatbot/graphs/contributors)

</div>
