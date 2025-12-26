# News Article Summarization using Seq2Seq with Attention

This project implements text summarization using Sequence-to-Sequence models with two attention mechanisms: **Bahdanau Attention** (Additive) and **Luong Attention** (Multiplicative).

## 📋 Problem Statement

In the era of modern digital journalism, thousands of news articles are produced every hour across different platforms, leading to an overwhelming volume of information. This project automatically generates concise, coherent, and factually accurate summaries of news articles using sequence-to-sequence neural network models.

## 🎯 Key Objectives

- Identify the most important sentences and events in a news article
- Generate readable summaries
- Avoid errors and hallucinations
- Compare Bahdanau and Luong attention mechanisms

## 📊 Dataset

**Source**: [CNN/DailyMail News Text Summarization](https://www.kaggle.com/datasets/gowrishankarp/newspaper-text-summarization-cnn-dailymail)

The dataset is already organized in the `data/` directory:
- `train.csv` - Training data
- `validation.csv` - Validation data
- `test.csv` - Test data

## 🛠️ Requirements

Install the required packages using pip:

```bash
pip install tensorflow pandas numpy matplotlib scikit-learn rouge-score
```

### Required Libraries:
- `tensorflow` - Deep learning framework
- `pandas` - Data manipulation
- `numpy` - Numerical operations
- `matplotlib` - Visualization
- `scikit-learn` - ML utilities
- `rouge-score` - Evaluation metrics

## 🚀 Getting Started

### 1. Setup Environment

For Windows laptop training, it's recommended to use GPU if available:

```bash
# For GPU support (optional but recommended)
pip install tensorflow-gpu
```

### 2. Run the Notebook

Open `seq2seq_summarization.ipynb` in Jupyter Notebook or VS Code and execute cells sequentially.

The notebook is structured as follows:

1. **Import Libraries** - Setup and dependencies
2. **Load Dataset** - Load and explore data
3. **Create Subset** - Sample data for faster training
4. **Preprocessing** - Clean and prepare text
5. **Tokenization** - Convert text to sequences
6. **Bahdanau Model** - Build and train additive attention model
7. **Luong Model** - Build and train multiplicative attention model
8. **Comparison** - Compare both models
9. **Inference** - Generate summaries
10. **Evaluation** - Calculate ROUGE scores
11. **Visualization** - Plot results
12. **Save Models** - Export trained models

### 3. Training Time Optimization

The notebook is optimized for laptop training:
- Uses subset of 20,000 training samples (adjustable)
- Batch size: 64
- Early stopping with patience=2
- Model checkpointing for best weights

**Estimated Training Time**: 
- ~30-60 minutes per model on laptop CPU
- ~10-20 minutes per model with GPU

To adjust the subset size, modify in Cell 7:
```python
SUBSET_SIZE = 20000  # Increase/decrease based on your laptop's capacity
```

## 🏗️ Model Architecture

### Encoder
- Bidirectional LSTM
- Embedding dimension: 128
- Latent dimension: 256

### Decoder
- LSTM with Attention
- Teacher forcing during training
- Start/End tokens for sequence generation

### Attention Mechanisms

**1. Bahdanau Attention (Additive)**
```
score = V * tanh(W1*query + W2*values)
context = Σ(attention_weights * values)
```

**2. Luong Attention (Multiplicative)**
```
score = query^T * W * values
context = Σ(attention_weights * values)
```

## 📈 Evaluation Metrics

The models are evaluated using ROUGE scores:
- **ROUGE-1**: Unigram overlap
- **ROUGE-2**: Bigram overlap
- **ROUGE-L**: Longest common subsequence

## 💾 Saved Outputs

After training, the following files are saved:
- `bahdanau_attention_model.h5` - Bahdanau model
- `luong_attention_model.h5` - Luong model
- `article_tokenizer.pkl` - Article tokenizer
- `summary_tokenizer.pkl` - Summary tokenizer
- `model_config.pkl` - Model configuration
- `bahdanau_model_best.h5` - Best Bahdanau checkpoint
- `luong_model_best.h5` - Best Luong checkpoint

## 🎯 Key Features

✅ **Data Processing**: Comprehensive text cleaning and preprocessing
✅ **Dual Attention**: Both Bahdanau and Luong implementations
✅ **Optimized Training**: Subset sampling for faster training
✅ **Error Handling**: OOV token handling, padding, masking
✅ **Evaluation**: ROUGE score calculation
✅ **Visualization**: Training curves and metric comparisons
✅ **Custom Testing**: Function to summarize custom articles

## 📝 Usage Example

After training, use the models to summarize custom articles:

```python
custom_article = """
Your news article text here...
"""

# Summarize with Bahdanau model
bahdanau_summary = summarize_custom_article(custom_article, bahdanau_model, "Bahdanau")

# Summarize with Luong model
luong_summary = summarize_custom_article(custom_article, luong_model, "Luong")
```

## 🔧 Troubleshooting

### Memory Issues
If you encounter memory errors:
1. Reduce `SUBSET_SIZE` (e.g., to 10000 or 5000)
2. Decrease `batch_size` (e.g., to 32 or 16)
3. Reduce `max_article_len` and `max_summary_len`

### Slow Training
To speed up training:
1. Use GPU if available
2. Reduce subset size
3. Reduce number of epochs
4. Use smaller embedding/latent dimensions

### CUDA/GPU Errors (Windows)
If GPU isn't detected:
```bash
# Check TensorFlow GPU support
python -c "import tensorflow as tf; print(tf.config.list_physical_devices('GPU'))"

# Install CUDA and cuDNN compatible with your TensorFlow version
```

## 📚 Project Structure

```
news v2/
├── seq2seq_summarization.ipynb  # Main notebook
├── README.md                     # This file
├── data/
│   ├── train.csv                # Training data
│   ├── validation.csv           # Validation data
│   └── test.csv                 # Test data
└── (generated after training)
    ├── bahdanau_attention_model.h5
    ├── luong_attention_model.h5
    ├── article_tokenizer.pkl
    ├── summary_tokenizer.pkl
    └── model_config.pkl
```

## 🎓 Learning Outcomes

- Understanding Seq2Seq architectures
- Implementing attention mechanisms from scratch
- Comparing different attention types
- Text preprocessing and tokenization
- Model evaluation with ROUGE metrics
- Optimizing neural networks for resource-constrained environments

## 🚧 Future Improvements

- [ ] Train on full dataset for better performance
- [ ] Implement beam search decoding
- [ ] Add coverage mechanism to avoid repetition
- [ ] Experiment with transformer-based models
- [ ] Fine-tune pre-trained models (BART, T5, PEGASUS)
- [ ] Add BPE/WordPiece tokenization
- [ ] Implement inference optimization

## 📄 License

This project is for educational purposes.

## 🤝 Acknowledgments

- Dataset: CNN/DailyMail News Summarization
- TensorFlow/Keras for deep learning framework
- ROUGE score implementation

---

**Note**: Execute the notebook cells sequentially. Each cell builds upon the previous ones. Do not skip cells unless you're resuming from saved models.
