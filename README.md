# Sentiment Analyzer

Describes the tone of a text: positive, neutral and negative scores, emotions and key phrases.

The analysis comes from an open AI model (gpt-oss-120b) hosted by Groq, so the scores are the model's estimates. No model is trained here. For a trained classifier measured on unseen data, see [review-sentiment](https://github.com/Dakshjain2006/review-sentiment).

## Run it

You need [Node.js](https://nodejs.org/) 20 or newer and a free [Groq API key](https://console.groq.com/keys).

```bash
npm install
cp .env.example .env      # then add your API key to .env
npm start                 # http://localhost:3000
```

The API key stays on the server. It is never sent to the browser.

## Tech stack
Node.js · Express · HTML5 · CSS3 · JavaScript · Groq API

---
Built by **Daksh Jain** · B.Tech CSAI, NSUT
