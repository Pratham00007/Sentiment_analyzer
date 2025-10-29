
# 🤖 Sentiment Analysis Project

This project performs **Sentiment Analysis** on a given text file (`review.txt`) to determine the overall emotional tone (positive, negative, or neutral) using the **TextBlob** library. It also includes the necessary setup for web scraping and article analysis using the `newspaper3k` library, although that functionality is commented out in the current notebook.

-----

## 🚀 Getting Started

Follow these instructions to set up and run the sentiment analysis on your local machine.

### Prerequisites

This project requires **Python 3.x**.

### Installation

1.  **Clone the repository:**

    ```bash
    git clone <repository-url>
    cd <repository-name>
    ```

2.  **Install the required Python packages:**
    [cite\_start]The dependencies are listed in `requirements.txt`[cite: 1].

    ```bash
    pip install -r requirements.txt
    ```

    [cite\_start]This will install `nltk`, `textblob`, and `newspaper3k`[cite: 1].

3.  **Download NLTK data:**
    [cite\_start]The project uses NLTK's `punkt` and `punkt_tab` packages, which are downloaded within the notebook[cite: 2]. If you run the notebook, this step will be performed automatically.

-----

## 📂 Project Files

| File Name | Description |
| :--- | :--- |
| `main.ipynb` | The main Jupyter Notebook containing the code for loading the review data and performing sentiment analysis. |
| `review.txt` | The input text file containing the review data to be analyzed. |
| `requirements.txt` | A list of all required Python libraries. |

-----

## 💻 Usage

The core of the project is implemented in `main.ipynb`.

1.  **Open the Jupyter Notebook:**

    ```bash
    jupyter notebook main.ipynb
    ```

2.  **Run the cells:**
    Execute all cells in the notebook sequentially.

      * [cite\_start]**Data Loading:** The cell with the code `with open('review.txt','r') as f: text=f.read()` reads the content from the `review.txt` file[cite: 2].
      * **Analysis:** The final code cell uses `TextBlob(text).sentiment.polarity` to calculate the sentiment polarity.
      * [cite\_start]**Output:** The script prints the **sentiment polarity** score[cite: 2].

### Understanding the Output

The sentiment polarity score ranges from **-1.0** to **+1.0**:

  * **Near -1.0:** Highly **Negative** sentiment.
      * [cite\_start]*Example: The current output for `review.txt` is **-0.833...**[cite: 2], indicating a strong negative review.*
  * **Near 0.0:** **Neutral** sentiment.
  * **Near +1.0:** Highly **Positive** sentiment.

### Article Analysis (Commented Out)

The notebook also includes commented-out code that demonstrates how to:

  * [cite\_start]Import the `Article` class from `newspaper`[cite: 2].
  * [cite\_start]Download, parse, and perform Natural Language Processing (NLP) on a web article (e.g., about Mathematics)[cite: 2].
  * [cite\_start]Print the article's full text and summary[cite: 2].

You can uncomment these cells to test the `newspaper3k` functionality.

-----

## 🛠️ Built With

  * **Python 3**
  * **TextBlob** - For fast and simple sentiment analysis[cite: 1].
  * **NLTK** - Used by TextBlob for tokenization[cite: 1, 2].
  * **newspaper3k** - For extracting and parsing articles from web URLs (currently optional/commented out)[cite: 1, 2].

