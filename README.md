# AI Debate Judge

A real-time multiplayer debate platform with AI-powered judging using Groq's Llama and Whisper models.

## Features

- **Multiplayer Debates**: Two players debate in real-time with WebRTC video streaming
- **Live Video**: See your opponent during the debate with side-by-side video feeds
- **Speech-to-Text**: Automatic transcription using Groq Whisper API
- **AI Judging**: Comprehensive debate analysis using Groq Llama 3.3 70B
- **Public Forum Format**: 8 speeches across 4 rounds (Constructive, Rebuttal, Summary, Final Focus)
- **Real-time Sync**: Firebase Realtime Database for instant synchronization

## Tech Stack

- Pure HTML/CSS/JavaScript (no build tools)
- Firebase Realtime Database
- WebRTC for peer-to-peer video
- Groq API (Whisper + Llama 3.3 70B)
- Deployed on Vercel

## How to Use

1. Visit [ondemandjudge.vercel.app](https://ondemandjudge.vercel.app)
2. Create a debate room or join with a room code
3. Wait for both players to connect
4. Start the debate and speak when it's your turn
5. Each speech has a 5-minute time limit
6. After all 8 speeches, get AI-powered judging results

## Debate Format

- **Round 1**: Constructive Speeches (Pro then Con)
- **Round 2**: Rebuttal Speeches (Pro then Con)
- **Round 3**: Summary Speeches (Pro then Con)
- **Round 4**: Final Focus (Pro then Con)

## Judging Criteria

The AI judge evaluates both teams on:
- Claims Quality (0-10)
- Evidence Strength (0-10)
- Persuasiveness (0-10)

Winner is determined by overall score and detailed reasoning.

## Local Development

1. Clone this repository
2. Open `index.html` in a browser
3. Replace `YOUR_GROQ_API_KEY_HERE` with your actual Groq API key (line 1128)
4. Set up Firebase project and add your config if needed

**Note**: The API key is currently hardcoded for simplicity. For production, consider using environment variables or a backend proxy.

## License

MIT
