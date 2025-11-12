# SpiderChat: Web Content Chat Assistant

A powerful Streamlit web application that crawls websites, extracts content, and enables interactive chat conversations with the website's content using Retrieval-Augmented Generation (RAG).

## 🌟 Features

- **Website Crawling**: Asynchronous web crawling with configurable depth and page limits
- **Content Extraction**: Intelligent extraction of website content using Crawl4AI
- **RAG-Powered Chat**: Chat with website content using LangChain and OpenAI GPT models
- **Vector Search**: FAISS-based vector storage for efficient content retrieval
- **Interactive UI**: Clean Streamlit interface for easy website selection and chatting
- **Source Attribution**: View sources for chat responses
- **Session Management**: Persistent chat history during sessions

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- OpenAI API key

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/JustCodeIt7/SpiderChat.git
   cd SpiderChat
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Create a `.env` file in the root directory and add your OpenAI API key:

   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   ```

### Running the App

```bash
streamlit run app.py
```

The app will open in your default web browser at `http://localhost:8501`.

## 📖 Usage

1. **Configure Settings**: Enter the website URL you want to crawl in the sidebar
2. **Adjust Crawl Parameters**: Set maximum pages and crawl depth
3. **Crawl & Process**: Click the "🕷️ Crawl & Process" button to extract and process the website content
4. **Start Chatting**: Ask questions about the website content in the chat interface
5. **View Sources**: Expand the "📚 Sources" section to see which pages contributed to the answer

## 🛠️ Dependencies

- `streamlit` - Web app framework
- `crawl4ai` - Asynchronous web crawling
- `langchain` - LLM framework for RAG
- `langchain-openai` - OpenAI integrations
- `langchain-community` - Community vector stores
- `faiss-cpu` - Vector similarity search
- `beautifulsoup4` - HTML parsing
- `python-dotenv` - Environment variable management

## 🔧 Configuration

### Environment Variables

- `OPENAI_API_KEY`: Your OpenAI API key (required)

### Crawl Settings

- **Maximum Pages**: Number of pages to crawl (1-50, default: 5)
- **Crawl Depth**: How deep to crawl from the starting URL (0-5, default: 1)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with [Streamlit](https://streamlit.io/)
- Powered by [Crawl4AI](https://github.com/unclecode/crawl4ai)
- RAG implementation using [LangChain](https://www.langchain.com/)
- Vector search with [FAISS](https://github.com/facebookresearch/faiss)
