# Segment Studio 🚀

Segment Studio is a powerful Streamlit application designed to automate the process of data clustering and segment analysis. It uses K-Means clustering to group data points and leverages the LLaMA-3 model via Hugging Face to generate descriptive names and summaries for each cluster.

## Features

- **CSV Upload**: Easily upload your datasets for analysis.
- **Elbow Method (WCSS)**: Interactive slider to determine the optimal number of clusters ($k$).
- **Automated Clustering**: Fast K-Means implementation with deterministic labeling.
- **AI-Powered Insights**: Uses LLaMA-3 to analyze cluster averages and categorical distributions to provide human-readable segment names.
- **Export Results**: Download your clustered data directly as a new CSV.

## Installation

1. **Clone the repository** (or download the files).
2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

## Configuration

The application requires a Hugging Face API token to access the LLaMA model.

1. Create a `.env` file in the root directory.
2. Add your Hugging Face token to the `.env` file:
```env
HF_TOKEN=your_huggingface_token_here
```
*Note: You can get your token from [Hugging Face Settings](https://huggingface.co/settings/tokens).*

## Usage

Run the application using Streamlit:

```bash
streamlit run auto_cluster.py
```

## How it Works

1. **Upload**: Load your CSV data.
2. **Preprocess**: The app automatically handles scaling for numeric data and one-hot encoding for categorical data.
3. **Optimize**: Use the Elbow Plot to find the best $k$ value.
4. **Cluster**: Generate clusters based on your selected $k$.
5. **Describe**: Let LLaMA-3 analyze the results and provide business-friendly descriptions for each group.
6. **Download**: Get your enriched dataset.
