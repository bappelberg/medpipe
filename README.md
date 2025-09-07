# MEDPIPE - A Whisper Audio Transcription & Summary Tool

Medpipe is a Python application that transcribes audio files using OpenAI's Whisper model and generates summaries using GPT-3.5-turbo. The tool features a simple GUI for easy file selection and displays both transcription and summary results.

## Features

- **Audio Transcription**: Convert audio files (i.e. MP3) to text using Whisper
- **AI-Powered Summaries**: Generate concise summaries using OpenAI's GPT-3.5-turbo
- **User-Friendly GUI**: Simple tkinter interface for file selection
- **Automatic File Saving**: Saves transcriptions and summaries to text files
- **GPU Support**: Automatically detects and uses CUDA if available for faster processing

## Prerequisites

- Python 3.7 or higher
- OpenAI API key
- Required Python packages (see Installation section)

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/bappelberg/medpipe.git
   cd medpipe
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

   Or install manually:
   ```bash
   pip install openai-whisper torch openai python-dotenv tkinter
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the project root:
   ```
   OPEN_API_KEY=your_openai_api_key_here
   ```

## Usage

### Running the Application

1. **Basic version** (`main.ipynb`):
   ```bash
   jupyter notebook main.ipynb
   ```

2. **Enhanced version** (`enhance.ipynb`):
   ```bash
   jupyter notebook enhance.ipynb
   ```

### Using the GUI

1. Launch the application
2. Click "Select Audio File" (or "Välj Ljudfil" in Swedish version)
3. Choose an audio file (e.g. MP3)
4. Wait for transcription and summarization to complete
5. View results in the GUI window
6. Files are automatically saved:
   - `transcription.txt` - Full transcription
   - `summary.txt` - AI-generated summary

## Supported Audio Formats

- MP3
- WAV
- M4A

## File Structure

```
whisper-transcription-tool/
├── main.ipynb          # Basic version with Swedish interface
├── enhance.ipynb       # Enhanced version with improved structure
├── .env               # Environment variables (create this)
├── README.md          # This file
└── requirements.txt   # Python dependencies
```

## Configuration

### Whisper Model

The application uses the "base" Whisper model by default. You can change this in the code:

```python
model = whisper.load_model("base", device=device)
```

Available models: `tiny`, `base`, `small`, `medium`, `large`

### OpenAI Model

Currently configured to use `gpt-3.5-turbo`. You can modify this in the `get_summary_from_openai` function:

```python
model="gpt-3.5-turbo"
```

## Requirements

The project requires the following Python packages:

- `openai-whisper` - Audio transcription
- `torch` - Machine learning framework
- `openai` - OpenAI API client
- `python-dotenv` - Environment variable management
- `tkinter` - GUI framework (usually included with Python)

## GPU Support

The application automatically detects CUDA availability and uses GPU acceleration when possible. For CPU-only systems, it falls back to CPU processing with appropriate warnings suppressed.

## Error Handling

The application includes comprehensive error handling for:
- File selection cancellation
- Audio transcription errors
- OpenAI API failures
- File writing errors

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [OpenAI Whisper](https://github.com/openai/whisper) for speech-to-text capabilities
- [OpenAI API](https://openai.com/api/) for text summarization
- Built with Python and tkinter for cross-platform compatibility

## Support

If you encounter any issues or have questions, please open an issue in the GitHub repository.

## Changelog

### Version 1.0
- Initial release with basic transcription and summarization
- GUI interface with file selection
- Automatic file saving functionality
- GPU support detection