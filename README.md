# Multilingual Semantic FAQ Chatbot

A desktop chatbot built with Python, Tkinter, and Sentence Transformers. The application uses semantic similarity rather than exact keyword matching to select the most relevant response from a large predefined question-and-answer dataset.

The current dataset contains **15,000 Q&A pairs** across **15 categories**. Search phrases include both English and Greek terms, while most chatbot responses are written in Greek.

## Features

- Semantic question matching with `sentence-transformers`
- Pretrained `all-MiniLM-L6-v2` embedding model
- Cosine-similarity scoring for response selection
- 15,000 predefined Q&A pairs
- English and Greek search terms
- Tkinter desktop interface
- Scrollable chat history
- Match-confidence display
- Send-on-Enter support
- Clear-chat button
- Configurable confidence threshold

## Categories

The dataset contains 1,000 Q&A pairs for each of the following categories:

1. Technology
2. Education
3. Health and Wellness
4. Food and Cooking
5. Home and Everyday Life
6. Travel and Transportation
7. Career and Work
8. Finance
9. Entertainment and Culture
10. Relationships and Communication
11. Animals and Nature
12. Science and the World
13. Law and Society
14. Content Creation
15. Decision-Making and Personal Organization

## How It Works

1. The application loads the `all-MiniLM-L6-v2` Sentence Transformer model.
2. Every predefined question is converted into an embedding when the program starts.
3. The user's message is converted into an embedding.
4. Cosine similarity is calculated between the user message and all stored questions.
5. The response associated with the highest-scoring question is returned.
6. When the best score is below the configured threshold, a fallback response is displayed.

The main matching logic is equivalent to:

```python
input_embedding = model.encode(user_input, convert_to_tensor=True)
similarities = util.cos_sim(input_embedding, question_embeddings)[0]
best_idx = similarities.argmax().item()
best_score = similarities[best_idx].item()
```

## Requirements

- Python 3.9 or newer recommended
- Tkinter
- Sentence Transformers
- PyTorch, installed automatically as a dependency of Sentence Transformers in most environments

## Installation

### 1. Clone or download the project

Place the Python source file in a project directory. The examples below assume that it is named `chatbot.py`.

### 2. Create a virtual environment

#### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
```

#### Linux or macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install the Python dependency

```bash
pip install sentence-transformers
```

Tkinter is normally included with Python on Windows and macOS. On Debian- or Ubuntu-based Linux distributions, install it separately when necessary:

```bash
sudo apt update
sudo apt install python3-tk
```

## Running the Application

```bash
python chatbot.py
```

On systems where the Python 3 executable is named `python3`, use:

```bash
python3 chatbot.py
```

The first launch may take longer because the pretrained model must be downloaded and cached locally.

## Usage

1. Start the application.
2. Enter a question in English or Greek.
3. Press **Enter** or select **Send**.
4. Review the similarity score and the selected response.
5. Select **Clear Chat** to reset the conversation area.

Example questions:

```text
What is RAM?
Recommend a laptop for work.
Πώς μπορώ να οργανώσω καλύτερα τον χρόνο μου;
Θέλω ιδέες για ένα οικονομικό γεύμα.
```

## Project Structure

A minimal project layout can be organized as follows:

```text
project/
├── chatbot.py
├── README.md
└── requirements.txt
```

An optional `requirements.txt` file can contain:

```text
sentence-transformers
```

## Configuration

### Similarity Threshold

The minimum accepted similarity score is controlled by:

```python
THRESHOLD = 0.2
```

Increase this value to require closer matches and reject more uncertain questions. Decrease it to accept broader or less precise matches.

A higher threshold can improve precision but may cause more fallback responses. A lower threshold can improve recall but may return unrelated answers.

### Window Settings

The title, size, colors, fonts, and other interface settings are configured inside `ChatbotUI.__init__()`.

For example:

```python
self.root.title("Technology Chatbot")
self.root.geometry("500x600")
```

### Dataset

Each dataset item is a tuple containing a searchable question phrase and its response:

```python
qa_pairs = [
    (
        "search terms and example question",
        "Response returned by the chatbot"
    ),
]
```

To add a new response, append another tuple to `qa_pairs`. The question field can include synonyms, alternate phrasing, and terms from multiple languages to improve semantic retrieval.

## Performance Notes

All question embeddings are generated during application startup:

```python
question_embeddings = model.encode(
    question_texts,
    convert_to_tensor=True
)
```

With 15,000 entries, startup time and memory use depend on the computer's processor, available RAM, PyTorch installation, and whether the model has already been cached.

For larger datasets or faster startup, consider:

- Saving the generated embeddings to disk
- Loading cached embeddings at startup
- Encoding questions in batches
- Using an approximate nearest-neighbor index such as FAISS
- Moving the dataset into JSON, CSV, SQLite, or another external data source
- Separating the user interface, retrieval engine, and dataset into different modules

## Known Issues

The current source contains a few interface-text inconsistencies:

- The main window is branded as a **Technology Chatbot**, although the dataset covers 15 general categories.
- The clear-chat message refers to a **Recipe Chatbot**.
- The low-confidence fallback asks the user about pasta, desserts, or vegan recipes.

These strings should be replaced with consistent general-purpose wording. For example:

```python
"Welcome! Ask me a question in English or Greek."
```

and:

```python
"Sorry, I could not find a confident match. Try rephrasing your question."
```

## Limitations

- Responses are selected from a fixed dataset; the application does not generate new answers.
- Conversation context is not remembered between messages.
- The confidence score is a similarity score, not a calibrated probability.
- A low threshold may produce plausible but irrelevant matches.
- The entire dataset is embedded at startup.
- Most stored responses are in Greek, even when the input is written in English.
- The application requires a graphical desktop environment because it uses Tkinter.

## Suggested Improvements

- Store the dataset in an external file or database
- Cache embeddings between runs
- Add category filtering
- Add top-k candidate inspection
- Improve fallback handling
- Normalize interface language and branding
- Add automated tests for matching quality
- Add logging and exception handling
- Run model inference outside the Tkinter UI thread
- Package the program with PyInstaller for desktop distribution

## Privacy

The matching process runs locally after the model has been downloaded. The application does not contain code that sends user messages to an external API. Network access may still be required during the first run to download the pretrained model.

## License

No license is currently specified. Add a `LICENSE` file before publishing or distributing the project.
