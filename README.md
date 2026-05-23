# JARVIS - AI Assistant for Your Laptop

A Python-based AI assistant inspired by JARVIS from Iron Man. Features voice recognition, text-to-speech, and intelligent conversation capabilities.

## Features

- 🎤 **Voice Recognition** - Speak commands and queries
- 🔊 **Text-to-Speech** - JARVIS responds with natural audio
- 💬 **AI Conversation** - Intelligent responses using OpenAI GPT
- ⚡ **System Commands** - Control your laptop (open apps, check weather, etc.)
- 🎯 **Command Execution** - Pre-built commands for common tasks
- 🌐 **Web Integration** - Search the web, get news, weather updates

## Requirements

- Python 3.8+
- Microphone and speakers
- Internet connection (for AI and web features)

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/viradiyahaksh21-collab/haksh.git
   cd haksh
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up API keys**
   - Create a `.env` file in the root directory
   - Add your OpenAI API key:
     ```
     OPENAI_API_KEY=your_api_key_here
     ```

4. **Run JARVIS**
   ```bash
   python jarvis.py
   ```

## Usage

Once JARVIS is running, you can give voice commands like:

- "JARVIS, what's the weather?"
- "Open Google Chrome"
- "What time is it?"
- "Tell me a joke"
- "Search for Python tutorials"
- "Set a reminder"
- "What's the news?"

## Project Structure

```
haksh/
├── jarvis.py              # Main JARVIS application
├── requirements.txt       # Python dependencies
├── config.py             # Configuration settings
├── voice_handler.py      # Speech recognition & TTS
├── ai_engine.py          # AI conversation engine
├── commands.py           # Command handlers
├── utils.py              # Utility functions
└── .env.example          # Environment variables template
```

## Configuration

Edit `config.py` to customize:
- Wake word
- Speech recognition language
- Response voice
- Command timeout
- AI model settings

## Commands

### Built-in Commands

| Command | Description |
|---------|-------------|
| `weather` | Get current weather |
| `time` | Get current time |
| `date` | Get current date |
| `joke` | Tell a joke |
| `news` | Read latest news |
| `open [app]` | Open an application |
| `close [app]` | Close an application |
| `search [query]` | Search the web |
| `help` | Show available commands |
| `exit` | Stop JARVIS |

## Development

### Adding Custom Commands

Edit `commands.py` to add new commands:

```python
@register_command('your_command')
def your_command_handler(args):
    """Your command description"""
    return "Response from JARVIS"
```

### Extending AI Capabilities

Modify `ai_engine.py` to customize AI behavior and add system prompts.

## Troubleshooting

- **Microphone not detected**: Check your audio input settings
- **Speech recognition issues**: Ensure good audio quality and speak clearly
- **API errors**: Verify your OpenAI API key is valid
- **TTS not working**: Check speaker volume and audio output device

## License

MIT License

## Contributing

Feel free to fork this project and submit pull requests for improvements!

---

**"I am JARVIS. I'll help you with anything you need."**
