# AI Chatbot - Vercel Deployment

A simple AI chatbot powered by Groq's Llama 3.1 model, ready to deploy on Vercel.

## 🚀 Quick Deploy

### Option 1: Deploy via GitHub (Recommended)

1.  Create a new GitHub repository
2. Upload these files to the repo
3. Go to [vercel.com](https://vercel.com)
4. Click "Add New" → "Project"
5. Import your GitHub repository
6. Add environment variable:
   - Key: `GROQ_API_KEY`
   - Value: Your Groq API key (get from https://console.groq.com)
7. Click "Deploy"

### Option 2: Deploy via Vercel CLI

```bash
npm i -g vercel
vercel
```

Then add the environment variable in the Vercel dashboard.

### Option 3: Drag & Drop

1. Zip all the files in this folder
2. Go to [vercel.com](https://vercel.com)
3. Drag the zip file to deploy
4. Add environment variable in project settings

## 🔑 Getting Your Groq API Key

1. Go to https://console.groq.com
2. Sign up (free, no credit card required)
3. Click "API Keys" in the left menu
4. Click "Create API Key"
5. Copy the key (starts with `gsk_`)

## 📁 Project Structure

```
chatbot-vercel/
├── index.html          # Frontend chatbot interface
├── api/
│   └── chat.js        # Serverless function (handles AI requests)
├── vercel.json        # Vercel configuration
└── README.md          # This file
```

## 🎉 After Deployment

Your chatbot will be live at: `https://your-project-name.vercel.app`

Anyone can use it by just visiting the URL - no API key needed!

## 💡 Features

- Clean, modern UI
- Conversation history maintained during session
- Fast responses powered by Groq
- Secure API key handling (hidden from users)
- Mobile responsive

## 🛠️ Customization

- Edit `index.html` to change the design
- Modify `api/chat.js` to change AI behavior (model, temperature, etc.)
- Current model: `llama-3.1-8b-instant` (fast and free)

## ⚠️ Important Notes

- The free Groq tier has generous limits but they exist
- Your API key is stored securely in Vercel environment variables
- All user requests go through YOUR API key
- Monitor usage at https://console.groq.com

## 🐛 Troubleshooting

**"Server configuration error"**
- Make sure you added `GROQ_API_KEY` environment variable in Vercel

**Slow responses**
- First request might be slow due to cold start
- Subsequent requests are fast

**API limits reached**
- Check your usage at console.groq.com
- Free tier resets monthly

Enjoy your chatbot! 🤖
