# Onboarding-RAG-Chatbot

A sophisticated RAG-based employee onboarding chatbot designed for the Umbrella Corporation, featuring personalized AI assistance with document retrieval and conversation management.

## 🌟 Features

- **RAG Implementation**: Retrieves relevant policy information from PDF documents using vector similarity search
- **Personalized Responses**: Tailors interactions based on employee data (name, position, department, skills)
- **Immersive Theme**: Authentic Umbrella Corporation branding with controlled, formal communication style
- **Conversation History**: Maintains chat session state across interactions
- **Employee Simulation**: Generates realistic employee profiles for testing and demonstration
- **Streaming Responses**: Real-time response generation for smooth user experience

## 🏗️ Architecture

### Core Components

- **`app.py`** - Main Streamlit application entry point
- **`assistant.py`** - Core chatbot logic with RAG chain implementation
- **`gui.py`** - Streamlit GUI interface with chat components
- **`prompts.py`** - System prompts and welcome message templates
- **`data/employee.py`** - Employee data generation using Faker library

### Technology Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| **Frontend** | Streamlit | Web interface and chat UI |
| **LLM** | Groq (Llama 3.1 8B) | Response generation |
| **Vector Store** | Chroma | Document embedding storage |
| **Embeddings** | BAAI/bge-small-en | Text vectorization |
| **Framework** | LangChain | RAG pipeline orchestration |
| **Document Processing** | PyPDFLoader | PDF parsing and chunking |
| **Data Generation** | Faker | Employee profile simulation |

## 🚀 Installation & Setup

### Prerequisites

- Python 3.8+
- CUDA-compatible GPU (recommended for faster embeddings)
- Groq API key

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Onboarding-RAG-Chatbot
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Environment Configuration

Create a `.env` file in the root directory:

```env
GROQ_API_KEY=your_groq_api_key_here
```

### 4. Prepare Data

Place your company policies PDF in the `data/` directory:
- Default: `data/umbrella_corp_policies.pdf`
- Update the path in `app.py` if using a different file

### 5. Run the Application

```bash
streamlit run app.py
```

The application will be available at `http://localhost:8501`

## 📖 Usage

### Starting the Chatbot

1. Launch the application using Streamlit
2. The chatbot will automatically:
   - Generate a random employee profile
   - Load and process the policy documents
   - Initialize the vector store
   - Display the welcome message

### Interacting with the Assistant

- **Chat Interface**: Type your questions in the chat input
- **Employee Context**: View your employee information in the sidebar
- **Policy Queries**: Ask about company policies, procedures, and guidelines
- **Personalized Help**: Get responses tailored to your role and department

### Example Queries

- "What are the safety protocols for the R&D department?"
- "How do I request time off?"
- "What are the guidelines for working with classified materials?"
- "Who is my supervisor and what are their responsibilities?"

## 🔧 Configuration

### Vector Store Settings

```python
# In app.py
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=2000,  # Adjust based on document complexity
    chunk_overlap=200  # Overlap for context continuity
)
```

### LLM Configuration

```python
# In app.py
llm = ChatGroq(model="llama-3.1-8b-instant")
```

### Employee Profile Generation

```python
# In data/employee.py
positions = ["Research Scientist", "Software Engineer", "Operations Manager", "HR Specialist", "Security Officer"]
departments = ["R&D", "IT", "Operations", "HR", "Security"]
```

## 🏢 Corporate Theme

The chatbot maintains the Umbrella Corporation persona with:

- **Formal Tone**: Reserved and calculated communication style
- **Security-Conscious**: Veiled language for sensitive topics
- **Professional Demeanor**: Direct, secure, and carefully limited responses
- **Clearance-Based**: Information access based on employee role and department

## 📊 Data Flow

```mermaid
graph TD
    A[User Query] --> B[Chat Interface]
    B --> C[RAG Pipeline]
    C --> D[Vector Store Retrieval]
    C --> E[Employee Context]
    D --> F[Relevant Policy Chunks]
    E --> G[Personalized Context]
    F --> H[LLM Processing]
    G --> H
    H --> I[Response Generation]
    I --> J[Stream Output]
    J --> K[Chat Interface]
```

## 🛠️ Development

### Project Structure

```
Onboarding-RAG-Chatbot/
├── app.py                 # Main application
├── assistant.py           # Core chatbot logic
├── gui.py                # Streamlit interface
├── prompts.py            # System prompts
├── requirements.txt      # Dependencies
├── .env                  # Environment variables
├── data/
│   ├── employee.py       # Employee data generation
│   ├── umbrella_corp_policies.pdf  # Policy documents
│   └── vectorstore/      # Chroma vector store
└── README.md             # This file
```

### Key Classes

- **`Assistant`**: Core RAG chain implementation
- **`AssistantGUI`**: Streamlit interface management
- **Employee Generation**: Faker-based profile creation

### Customization

1. **Company Branding**: Update prompts and logos in `gui.py` and `prompts.py`
2. **Document Sources**: Replace PDF and adjust chunking parameters
3. **Employee Roles**: Modify positions and departments in `employee.py`
4. **Response Style**: Adjust system prompt for different communication tones

## 🔍 Troubleshooting

### Common Issues

1. **Vector Store Initialization**
   - Ensure PDF is accessible and properly formatted
   - Check CUDA availability for embedding model

2. **API Connection**
   - Verify Groq API key in `.env` file
   - Check internet connectivity

3. **Memory Issues**
   - Reduce `chunk_size` for large documents
   - Use CPU embeddings if GPU memory is limited

### Performance Optimization

- **GPU Acceleration**: CUDA-enabled embeddings for faster processing
- **Caching**: Streamlit caching for vector store and employee data
- **Chunk Size**: Optimize based on document complexity and retrieval accuracy

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 Support

For questions and support:

- Create an issue in the repository
- Review the troubleshooting section
- Check the LangChain and Streamlit documentation

---

**Note**: This project is a demonstration of RAG implementation and is not affiliated with the actual Umbrella Corporation. All company references are fictional and for educational purposes only.