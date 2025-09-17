# 🧠 AI Productivity Booster

An intelligent productivity application that creates personalized daily, weekly, and monthly productivity strategies using AI agents. Built with Google's Gemini AI and the Agno framework for multi-agent orchestration.

## 🚀 Features

- **Multi-Agent System**: Specialized AI agents for different productivity aspects
- **Personalized Planning**: Custom routines based on your goals and preferences
- **Focus Training**: AI-powered focus improvement recommendations
- **Productivity Strategies**: Comprehensive planning with time management techniques
- **Interactive Interface**: Clean Streamlit UI with real-time planning

## 🛠️ Tech Stack

- **Python 3.8+**
- **Streamlit** - Web interface
- **Agno** - AI agent framework
- **Google Gemini AI** - Content generation
- **DuckDuckGo Tools** - Real-time research
- **python-dotenv** - Environment management

## 📋 Prerequisites

- Python 3.8 or higher
- Google Gemini API key

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd 97-productivity-booster-app
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   Create a `.env` file in the project root:
   ```env
   GOOGLE_API_KEY=your_gemini_api_key_here
   ```

4. **Run the application**
   ```bash
   streamlit run app.py
   ```

## 🎯 How to Use

1. **Set Your Profile**: Enter your name, work style, and distraction level
2. **Define Goals**: Set major and minor daily goals
3. **Plan Long-term**: Add weekly and monthly intentions
4. **Custom Instructions**: Add any specific requirements
5. **Generate Strategy**: Click "Generate My Productivity Strategy"
6. **Get Results**: Receive a comprehensive productivity plan

## 🏗️ Architecture

The application uses a multi-agent approach with three specialized agents:

### Agent Roles

1. **Routine Builder Agent**
   - Creates structured daily routines
   - Balances work, breaks, meals, and focus time
   - Incorporates productivity styles (Pomodoro, Deep Work, Balanced)

2. **Focus Trainer Agent**
   - Suggests focus improvement methods
   - Recommends distraction-blocking tools
   - Provides environment setup ideas

3. **Productivity Strategist Agent**
   - Combines routine and focus recommendations
   - Creates trackable, practical plans
   - Aligns with weekly and monthly visions

## 📁 Project Structure

```
97-productivity-booster-app/
├── app.py              # Main Streamlit application
├── requirements.txt    # Python dependencies
├── README.md          # Project documentation
├── LICENSE            # MIT License
└── .gitignore         # Git ignore rules
```

## 🔧 Configuration

### API Keys Setup

1. **Google Gemini API**:
   - Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Create a new API key
   - Add to your `.env` file

## 🎨 Features in Detail

### Productivity Styles
- **Pomodoro**: Time-blocked work sessions with breaks
- **Deep Work**: Extended focus periods for complex tasks
- **Balanced**: Mix of focused work and collaborative activities

### Distraction Levels
- **Low**: Minimal focus improvement needed
- **Moderate**: Some focus enhancement required
- **High**: Significant focus training recommended

### Planning Scope
- **Daily Goals**: Major and minor tasks for today
- **Weekly Vision**: Broader objectives for the week
- **Monthly Intentions**: Long-term strategic goals

## 🚀 Agent Capabilities

### Routine Builder
- Generates full-day schedules
- Prioritizes goals across time horizons
- Incorporates productivity methodologies
- Uses real-time research for trending techniques

### Focus Trainer
- Recommends focus techniques
- Suggests distraction-blocking tools
- Provides environment optimization tips
- Offers break and app usage guidelines

### Productivity Strategist
- Merges routine and focus recommendations
- Creates trackable implementation plans
- Uses tables for clarity
- Highlights major vs minor tasks

## 🎨 Customization

You can customize the application by:

- Modifying agent instructions and capabilities
- Adding new productivity methodologies
- Extending the planning timeframes
- Customizing the UI styling and layout

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙋‍♂️ Author

**Jyoti** - *AI Developer*

## 🔗 Links

- [Google Gemini AI](https://ai.google.dev/)
- [Streamlit](https://streamlit.io/)
- [Agno Framework](https://github.com/agno-ai/agno)

---

⭐ **Star this repository if you found it helpful!**
