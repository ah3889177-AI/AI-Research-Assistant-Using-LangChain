# AI Research Assistant Using LangChain

An academic research assistant built in Google Colab. It retrieves research papers and abstracts from OpenAlex, organizes research information, extracts relevant findings, and generates a structured report through a Gradio interface.

## Features

- Searches academic works using the OpenAlex API.
- Retrieves up to five relevant sources with available abstracts.
- Uses LangChain `PromptTemplate` objects to define research prompts.
- Produces an executive summary by selecting useful sentences from retrieved abstracts.
- Identifies applications, benefits, and challenges through keyword-based analysis.
- Extracts important research sentences and includes source links.
- Provides a simple Gradio interface for entering a research topic and viewing the report.

## Project File

- `AI_Research_Assistant_Using_LangChain_Assignment.ipynb` — complete Google Colab notebook.

## Requirements

- Python 3
- Internet connection
- Google Colab (recommended)

The notebook installs its Python dependencies in the first code cell.

## How to Run

1. Download the notebook from this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Select **File → Upload notebook** and upload the `.ipynb` file.
4. Run the notebook cells in order.
5. At the end, enter a research topic in the Gradio interface.
6. Click **Generate Research Report**.

## Data Source

Academic research metadata and abstracts are retrieved from the [OpenAlex API](https://openalex.org/).

## Methodology

The project retrieves academic abstracts from OpenAlex, selects useful sentences for the summary, and uses keyword-based matching to group information into applications, benefits, and challenges. Relevant sentences are also extracted as important findings.

## Notes

- Results depend on the availability and quality of abstracts returned by OpenAlex.
- The report is intended as a research aid; verify source material before academic use.
- The Gradio share link created by the notebook is temporary.

## Author

Abdul Hadi
