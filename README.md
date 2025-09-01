# Virtual Speech Coach

A modern web application that provides AI-powered speech coaching feedback. Practice your presentations and get instant, constructive feedback to improve your public speaking skills.

## Features

- **Text Input Mode**: Type or paste your speech text and get instant feedback
- **Practice Mode**: Record your speech using microphone and camera for real-time practice
- **AI-Powered Feedback**: Get detailed, constructive feedback on structure, clarity, tone, and delivery
- **Modern UI**: Beautiful, responsive design with smooth animations
- **Real-time Speech Recognition**: Live transcription of your spoken words
- **Camera Integration**: Optional video recording for visual feedback

## How to Use

### Getting Started

1. Open `index.html` in a modern web browser (Chrome, Firefox, Safari, Edge)
2. The application will load with Text Input mode as the default

### Text Input Mode

1. Click the "Text Input" button (already selected by default)
2. Type or paste your speech text in the large text area
3. Click "Get Feedback" to receive AI-powered coaching feedback
4. Review the detailed feedback in the "Your Coach's Feedback" section

### Practice Mode

1. Click the "Practice Mode" button
2. Allow camera and microphone access when prompted
3. Click "Start Recording" to begin your practice session
4. Speak clearly into your microphone - your words will appear in the live transcript
5. Click "Stop Recording" when you're finished
6. Click "Get Feedback" to receive coaching feedback on your spoken speech

## Technical Requirements

- **Browser**: Modern browser with Web Speech API support (Chrome, Firefox, Safari, Edge)
- **Microphone**: Required for Practice Mode
- **Camera**: Optional for Practice Mode (app will work with microphone only)
- **Internet Connection**: Required for AI feedback generation
- **API Key**: You'll need to add your Google Gemini API key to use the AI features

## Setup Instructions

### Adding Your API Key

To enable AI feedback, you need to add your Google Gemini API key:

1. Get a Google Gemini API key from [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Open `index.html` in a text editor
3. Find the line: `const apiKey = "";`
4. Replace the empty quotes with your API key: `const apiKey = "your-api-key-here";`
5. Save the file

### Running the Application

1. **Simple Method**: Double-click `index.html` to open in your default browser
2. **Local Server Method** (recommended for development):
   - Use a local server like Python's `http.server` or Node.js `live-server`
   - This ensures all features work properly, especially camera/microphone access

## Browser Compatibility

- **Chrome**: Full support for all features
- **Firefox**: Full support for all features
- **Safari**: Full support for all features
- **Edge**: Full support for all features

## Privacy & Security

- All speech processing happens locally in your browser
- Audio/video streams are not stored or transmitted
- Only your speech text is sent to the AI service for feedback
- No personal data is collected or stored

## Troubleshooting

### Camera/Microphone Access Issues

- Ensure your browser has permission to access camera and microphone
- Check browser settings and allow access when prompted
- Try refreshing the page and allowing permissions again

### Speech Recognition Not Working

- Ensure you're using a supported browser
- Check that your microphone is properly connected and working
- Speak clearly and ensure there's minimal background noise

### API Errors

- Verify your API key is correctly entered
- Check your internet connection
- Ensure you have sufficient API quota remaining

## Features in Detail

### AI Feedback Areas

The AI coach analyzes your speech for:
- **Structure**: Organization and flow of ideas
- **Clarity**: How well your message is communicated
- **Tone**: Appropriateness and effectiveness of your speaking style
- **Delivery**: Suggestions for improving presentation impact

### Speech Recognition

- Real-time transcription of spoken words
- Continuous recognition for extended practice sessions
- Automatic restart to maintain recording session
- Error handling for various speech recognition scenarios

### User Interface

- Responsive design that works on desktop and mobile
- Smooth animations and transitions
- Clear visual feedback for all user actions
- Accessible design with proper contrast and focus states

## Development

This application is built with:
- **HTML5**: Structure and semantic markup
- **CSS3**: Styling with Tailwind CSS framework
- **JavaScript**: Interactive functionality and API integration
- **Web Speech API**: Speech recognition capabilities
- **MediaDevices API**: Camera and microphone access
- **Google Gemini API**: AI-powered feedback generation

## License

This project is open source and available under the MIT License.

## Support

For issues or questions:
1. Check the troubleshooting section above
2. Ensure you're using a supported browser
3. Verify your API key is correctly configured
4. Check your internet connection and API quota
