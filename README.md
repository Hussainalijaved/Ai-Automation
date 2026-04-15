# AI-Powered WhatsApp Restaurant Chatbot (RAG) 🚀

An intelligent, autonomous WhatsApp chatbot built for restaurants using **n8n**, **Pinecone Vector Database**, and **Google Gemini 1.5 Flash**. This bot is designed to handle customer queries, share menu details, inform about opening hours, and answer frequently asked questions using Retrieval-Augmented Generation (RAG).

## 🌟 Features
- **Conversational AI**: Uses Google Gemini to understand natural language and provide human-like responses.
- **RAG Architecture**: Connects to a Pinecone vector database to retrieve the latest and most relevant restaurant data before answering.
- **Automated Routing**: Intelligently handles Meta Cloud API verification challenges and routes live WhatsApp messages dynamically.
- **24/7 Availability**: Provides instant replies to customers, improving user experience and engagement.

## 🛠️ Tech Stack
- **Workflow Automation**: [n8n](https://n8n.io/)
- **LLM / AI Agent**: Google Gemini 1.5 Flash
- **Embeddings**: Google Gemini Embeddings (`embedding-001`)
- **Vector Database**: Pinecone
- **Messaging API**: Meta WhatsApp Cloud API
- **Tunneling**: Ngrok (for local testing and exposure)

## 🗂️ Workflow Explanation

1. **Webhook Entry**: Receives `POST` and `GET` requests from the Meta Cloud API.
2. **Switch Logic**: Identifies if the request is a Webhook Verification Challenge or an actual customer message.
3. **AI Agent Processing**: 
   - Receives the user message (`$json.query.message` or `text.body`).
   - Connects with **Pinecone Vector Store Tool** to search the `restaurant-pro` namespace for relevant context.
   - Generates a highly accurate response using the LLM.
4. **WhatsApp Outbound**: Maps the generated output and sends it back to the exact sender's phone number via Meta's `messages` endpoint.

## 🚀 How to Setup & Run

### Prerequisites
- An active n8n instance.
- A Meta Developer Account with WhatsApp Cloud API configured.
- Pinecone Account with an initialized index containing your restaurant data.
- Google AI Studio API Key.

### Installation Steps
1. **Import the Workflow**: Download the `.json` workflow file from this repository and import it into your n8n workspace.
2. **Configure Credentials**:
   - Add your Google Gemini API key.
   - Add your Pinecone API key and specify your Index Name.
   - Add your Meta WhatsApp Access Token and Phone Number ID.
3. **Set Up the Webhook**:
   - Use `ngrok` or your production server domain to expose the n8n webhook URL.
   - In the Meta Dashboard, set your Callback URL to the n8n production webhook URL (e.g., `https://your-domain.com/webhook/wa-bot`).
   - Add your custom `Verify Token` and subscribe to `messages`.
4. **Activate**: Toggle the workflow to **Active** in n8n.

## 💡 Usage
Once active, simply send a message to the verified WhatsApp Business number (e.g., *"What is your menu today?"* or *"Are you open on Sundays?"*), and the bot will fetch the exact data from Pinecone and respond instantly!

---
*Built with ❤️ to automate restaurant customer support.*
