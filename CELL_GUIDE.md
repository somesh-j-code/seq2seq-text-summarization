# Cell-by-Cell Execution Guide

This guide explains what each cell does and what to expect when running `seq2seq_summarization.ipynb`.

## 📖 Execution Instructions

**IMPORTANT**: Execute cells in order. Do not skip cells unless resuming from saved models.

---

## Cell 1-2: Introduction (Markdown)
**Type**: Markdown
**Purpose**: Project overview and objectives
**Action**: Read only, no execution needed

---

## Cell 3: Import Libraries
**Type**: Code
**Expected Output**: 
```
TensorFlow version: 2.x.x
GPU Available: [list of GPU devices or empty list]
```
**Time**: 5-10 seconds
**Troubleshooting**: If import errors occur, run `pip install -r requirements.txt`

---

## Cell 4-5: Load Dataset
**Type**: Code
**Expected Output**: 
```
Training samples: ~287,000
Validation samples: ~13,000
Test samples: ~11,000
```
**Time**: 30-60 seconds (large files)
**Note**: This loads the full dataset but we'll use a subset later

---

## Cell 6-7: Create Subset
**Type**: Code
**Expected Output**: 
```
Training subset: 20,000 samples
Validation subset: 2,000 samples
Test subset: 2,000 samples
```
**Time**: 2-5 seconds
**Adjustable**: Change `SUBSET_SIZE` if needed

---

## Cell 8-9: Preprocess Text
**Type**: Code
**Expected Output**: Cleaned sample article and summary
**Time**: 30-60 seconds
**What it does**: 
- Converts to lowercase
- Removes special characters
- Adds start/end tokens

---

## Cell 10-11: Analyze Text Lengths
**Type**: Code
**Expected Output**: Statistics about article and summary lengths
**Time**: 5-10 seconds
**Purpose**: Determines optimal max_article_len and max_summary_len

---

## Cell 12-14: Tokenization
**Type**: Code
**Expected Output**: 
```
Article vocabulary size: ~50,000
Summary vocabulary size: ~20,000
X_train shape: (20000, 400)
y_train shape: (20000, 100)
```
**Time**: 20-40 seconds
**What it does**: Converts text to numerical sequences

---

## Cell 15-16: Bahdanau Attention Class
**Type**: Code
**Expected Output**: 
```
Bahdanau Attention class defined successfully!
```
**Time**: < 1 second
**Purpose**: Defines additive attention mechanism

---

## Cell 17: Build Bahdanau Model
**Type**: Code
**Expected Output**: Model architecture summary
**Time**: 5-10 seconds
**Parameters**: 
- Embedding dim: 128
- Latent dim: 256
- Total params: ~15-20 million

---

## Cell 18: Prepare Training Data
**Type**: Code
**Expected Output**: Training input shapes
**Time**: 2-5 seconds
**Purpose**: Prepares data for teacher forcing

---

## Cell 19: Train Bahdanau Model ⏱️
**Type**: Code
**Expected Output**: Training progress for each epoch
**Time**: **30-90 minutes** (depending on hardware)
**What to expect**:
```
Epoch 1/10
313/313 [======] - 250s - loss: 4.5432 - accuracy: 0.3245 - val_loss: 3.8765
...
Epoch stopped early due to no improvement
```
**Note**: Early stopping may terminate before 10 epochs

---

## Cell 20-21: Luong Attention Class
**Type**: Code
**Expected Output**: 
```
Luong Attention class defined successfully!
```
**Time**: < 1 second
**Purpose**: Defines multiplicative attention mechanism

---

## Cell 22: Build Luong Model
**Type**: Code
**Expected Output**: Model architecture summary
**Time**: 5-10 seconds
**Similar to**: Bahdanau model but with different attention

---

## Cell 23: Train Luong Model ⏱️
**Type**: Code
**Expected Output**: Training progress for each epoch
**Time**: **30-90 minutes** (depending on hardware)
**Note**: Similar training time as Bahdanau model

---

## Cell 24-25: Compare Training Results
**Type**: Code
**Expected Output**: 
- Two plots: Loss and Accuracy comparison
- Final metrics for both models
**Time**: 2-5 seconds
**Purpose**: Visual comparison of training performance

---

## Cell 26-27: Inference Function
**Type**: Code
**Expected Output**: 
```
Decode sequence function created!
```
**Time**: < 1 second
**Purpose**: Defines function to generate summaries

---

## Cell 28-29: Generate Sample Summaries
**Type**: Code
**Expected Output**: 5 examples with:
- Original article (first 300 chars)
- Original summary
- Bahdanau prediction
- Luong prediction
**Time**: 2-5 minutes
**Purpose**: Compare model outputs

---

## Cell 30-31: ROUGE Score Setup
**Type**: Code
**Expected Output**: 
```
ROUGE scorer ready!
```
**Time**: 5-10 seconds (may install rouge-score package)
**Purpose**: Prepares evaluation metrics

---

## Cell 32: Generate Predictions
**Type**: Code
**Expected Output**: Progress updates every 20 samples
**Time**: 10-30 minutes for 100 samples
**Adjustable**: Change `eval_samples` for faster evaluation

---

## Cell 33: Calculate ROUGE Scores
**Type**: Code
**Expected Output**: 
```
EVALUATION RESULTS - ROUGE SCORES
Bahdanau Attention Model:
  ROUGE-1: 0.xxxx
  ROUGE-2: 0.xxxx
  ROUGE-L: 0.xxxx
...
WINNER: [Model Name] performs better!
```
**Time**: 5-10 seconds
**Purpose**: Quantitative model comparison

---

## Cell 34-35: Visualize ROUGE Comparison
**Type**: Code
**Expected Output**: Bar chart comparing ROUGE scores
**Time**: 2-3 seconds
**Purpose**: Visual comparison of model performance

---

## Cell 36-37: Model Summary
**Type**: Code
**Expected Output**: Comprehensive project summary
**Time**: < 1 second
**Purpose**: Overview of entire project

---

## Cell 38-39: Save Models
**Type**: Code
**Expected Output**: 
```
✅ Models and tokenizers saved successfully!
Saved files:
  • bahdanau_attention_model.h5
  • luong_attention_model.h5
  • article_tokenizer.pkl
  • summary_tokenizer.pkl
  • model_config.pkl
```
**Time**: 10-20 seconds
**Purpose**: Save trained models for future use

---

## Cell 40-41: Test Custom Article
**Type**: Code
**Expected Output**: Summaries for custom article from both models
**Time**: 5-10 seconds
**Purpose**: Demonstrate real-world usage
**Customizable**: Replace custom_article text with your own

---

## Cell 42: Conclusion (Markdown)
**Type**: Markdown
**Purpose**: Project summary and future improvements
**Action**: Read only

---

## ⚡ Quick Tips

### Speed Up Execution
1. **Reduce subset size**: Change `SUBSET_SIZE = 10000` in Cell 7
2. **Reduce batch size**: Change `batch_size=32` in training cells
3. **Reduce epochs**: Change `epochs=5` in training cells
4. **Reduce evaluation samples**: Change `eval_samples = 50` in Cell 32

### Handle Interruptions
If training is interrupted:
```python
# Load best checkpoint
from tensorflow.keras.models import load_model
bahdanau_model = load_model('bahdanau_model_best.h5')
```

### Monitor Progress
- Watch loss decrease and accuracy increase
- Early stopping will activate if no improvement
- Best model is automatically saved

### Memory Management
If you encounter memory errors:
1. Restart kernel
2. Run only essential cells
3. Reduce parameters as mentioned above

---

## 📊 Expected Results

### Typical Performance (20k training samples):
- **Training Loss**: 2.5 - 3.5 (final)
- **Validation Loss**: 3.0 - 4.0 (final)
- **Training Accuracy**: 45-55%
- **Validation Accuracy**: 40-50%
- **ROUGE-1**: 0.25 - 0.35
- **ROUGE-2**: 0.08 - 0.15
- **ROUGE-L**: 0.20 - 0.30

Note: Full dataset training would yield better results but takes much longer.

---

## 🐛 Common Issues During Execution

### Cell 3: Import Error
- **Solution**: `pip install tensorflow pandas numpy matplotlib scikit-learn`

### Cell 5: File Not Found
- **Solution**: Ensure `data/` folder contains CSV files

### Cell 19/23: Out of Memory
- **Solution**: Reduce `SUBSET_SIZE` and `batch_size`

### Cell 19/23: Very Slow
- **Solution**: Reduce `epochs` or use GPU

### Cell 31: Rouge-score Import Error
- **Solution**: `pip install rouge-score`

### Cell 32: Takes Too Long
- **Solution**: Reduce `eval_samples` to 20-50

---

## ✅ Execution Checklist

Before starting:
- [ ] All packages installed
- [ ] Dataset files in `data/` folder
- [ ] Sufficient disk space (2-3 GB for models)
- [ ] Sufficient RAM (8GB minimum)

During execution:
- [ ] Execute cells in order
- [ ] Wait for each cell to complete
- [ ] Monitor outputs for errors
- [ ] Check GPU utilization (if available)

After training:
- [ ] Models saved successfully
- [ ] ROUGE scores calculated
- [ ] Sample summaries generated
- [ ] Results visualized

---

## 🎯 Success Criteria

Your training is successful if:
1. Both models train without errors
2. Loss decreases over epochs
3. Validation loss doesn't increase drastically (no severe overfitting)
4. Generated summaries are somewhat coherent
5. ROUGE scores > 0.15 (for subset training)

Remember: Better results require full dataset training, but this takes much longer!

---

For questions or issues, refer to README.md or WINDOWS_SETUP.md
