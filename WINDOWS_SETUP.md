# Quick Setup Guide for Windows Laptop

## Step-by-Step Installation

### 1. Install Python
- Download Python 3.8+ from [python.org](https://www.python.org/downloads/)
- During installation, check "Add Python to PATH"

### 2. Install Required Packages

Open Command Prompt (cmd) or PowerShell and run:

```bash
# Navigate to project directory
cd "C:\path\to\news v2"

# Install dependencies
pip install -r requirements.txt
```

Or install packages individually:
```bash
pip install tensorflow pandas numpy matplotlib scikit-learn rouge-score
```

### 3. For GPU Support (Optional but Recommended)

If you have an NVIDIA GPU:

```bash
# Install TensorFlow with GPU support
pip install tensorflow-gpu

# You'll also need:
# - CUDA Toolkit 11.2+
# - cuDNN 8.1+
# Download from: https://developer.nvidia.com/cuda-downloads
```

### 4. Install Jupyter Notebook

```bash
pip install jupyter notebook
```

Or use VS Code with Jupyter extension (recommended).

### 5. Verify Installation

```bash
python -c "import tensorflow as tf; print('TensorFlow version:', tf.__version__)"
python -c "import tensorflow as tf; print('GPU available:', tf.config.list_physical_devices('GPU'))"
```

## Running the Notebook

### Option 1: Using Jupyter Notebook

```bash
# Start Jupyter
jupyter notebook

# Open seq2seq_summarization.ipynb in browser
```

### Option 2: Using VS Code (Recommended)

1. Open VS Code
2. Install "Jupyter" extension
3. Open `seq2seq_summarization.ipynb`
4. Select Python kernel
5. Run cells sequentially using Shift+Enter

## Training Tips for Windows Laptop

### If you have limited RAM (< 16GB):
- Reduce `SUBSET_SIZE` to 10000 or 5000
- Use `batch_size=32` instead of 64

### If training is slow:
- Reduce `epochs` to 5
- Reduce `max_article_len` to 300
- Use smaller subset

### To monitor GPU usage (if available):
Open a separate PowerShell window and run:
```bash
nvidia-smi -l 1
```

## Common Windows-Specific Issues

### Issue: "pip is not recognized"
**Solution**: Add Python Scripts to PATH
```bash
set PATH=%PATH%;C:\Python39\Scripts
```

### Issue: Long path errors
**Solution**: Enable long paths in Windows
- Run as Administrator:
```bash
reg add HKLM\SYSTEM\CurrentControlSet\Control\FileSystem /v LongPathsEnabled /t REG_DWORD /d 1
```

### Issue: Permission denied errors
**Solution**: Run Command Prompt as Administrator

### Issue: DLL load failed
**Solution**: Install Visual C++ Redistributable
- Download from: https://aka.ms/vs/16/release/vc_redist.x64.exe

## Expected Training Time on Windows Laptop

| Hardware | Time per Model (10 epochs) |
|----------|---------------------------|
| CPU only | 45-90 minutes |
| GTX 1650 | 20-30 minutes |
| RTX 3060 | 10-15 minutes |

## Memory Requirements

- **Minimum**: 8GB RAM
- **Recommended**: 16GB RAM
- **Optimal**: 16GB RAM + 4GB VRAM

## Save Checkpoints

Models are automatically saved during training:
- `bahdanau_model_best.h5`
- `luong_model_best.h5`

If training is interrupted, you can load these models:
```python
from tensorflow.keras.models import load_model
model = load_model('bahdanau_model_best.h5')
```

## Troubleshooting

### Training hangs or crashes:
1. Restart kernel
2. Reduce batch size and subset size
3. Close other applications

### Out of Memory error:
1. Reduce `SUBSET_SIZE` to 5000
2. Reduce `batch_size` to 16
3. Restart Python kernel

### Slow inference:
1. Use smaller `max_summary_len`
2. Load best checkpoints instead of final models
3. Consider using beam search with smaller beam size

## Next Steps

After setup, open `seq2seq_summarization.ipynb` and:
1. Execute cells one by one
2. Wait for each cell to complete before moving to next
3. Monitor output for any errors
4. Save models when training completes

---

For detailed usage, see README.md
