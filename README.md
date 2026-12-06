# Prerequisites
- Python 3.* (tested version was Python 3.13.3)

# Main notebooks
Run the ff. notebooks in order.
1. `0 - Imports.ipynb` - for installing all necessary packages.
2. `1 - Cleaning.ipynb` - produces a `cleaned_corpus.csv` which contains a cleaned `content` column of the dataset. It is required by the rest of the notebooks.
3. `2 - Analytics.ipynb` - produces a `tfidf_scores.csv` which contains the TF-IDF scores of the corpus. It is required by `3 - Clustering.ipynb`.
4. `3 - Clustering.ipynb` - creates a scatterplot of the generated clusters based on the TF-IDF scores.
5. `4 - Topic Modeling.ipynb` - produces the ff. `.csv` files:
   - `topics.csv` - contains all generated 20 topics with their corresponding words and probabilities based on the `LDAModel`
   - `top_topics.csv` - filtered from the main list of topics which only includes the top word and its probability for each topic. The automatically generated labels are included as well.
   - `topic_documents.csv` - contains the mapping between each topic and which documents have them, with the topic's corresponding score.
   - `top_topic_documents.csv` - filtered from the main list of topic-documents mapping which only includes the top topic per document.

# Supporting notebooks
The ff. notebooks were used for experimenting and analyzing with the results of clustering and topic modeling:
1. `3.1 - Clustering Analysis.ipynb` - used for looking into the dataset based on what appeared from the clusters.
2. `4.1 - Topic Analysis.ipynb` - used for creating pie charts of the yearly topic distribution. Requires the `top_topics.csv` and `top_topic_documents.csv` files.

# Dataset
The dataset was downloaded from https://huggingface.co/datasets/bettergovph/gov-library, specifically the `repacts` (Republic Acts). The filename is `repacts.parquet`.

# Other Files
Some documents were found to be missing some sections when comparing with other online source of Republic Acts and these were fixed by copying the complete text into `ra_<number>_complete.txt` files.