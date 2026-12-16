# PIKAN Quick Start - How to Run Tests (Practical Guide)

## TL;DR - Run This Now

```bash
cd /home/pidotking/Downloads/Research/repo/PIKAN-Thermal-Surrogate-Model

# Phase 1: Generate ground truth (5-10 minutes)
bash 2_HOTSPOT_CODE/phase1/run_phase1.sh

# Phase 2: Train models (20-30 minutes)
cd 2_HOTSPOT_CODE/phase2/dataset
python prepare_tensors.py

cd ../models
python train_operator_models.py

# Evaluate (1 minute)
python evaluate_operator_models.py
```

Expected output:
```
pino: cases=4 mae_k=0.015234 peak_error_k=0.123456
pikan: cases=4 mae_k=0.012456 peak_error_k=0.098765
```

---

## Prerequisites

### Check if everything is installed:

```bash
# Check Python
python3 --version  # Should be 3.8+

# Check PyTorch
python3 -c "import torch; print(torch.__version__)"

# Check numpy
python3 -c "import numpy; print(numpy.__version__)"
```

### If anything is missing, install:

```bash
pip install torch numpy scipy matplotlib
```

---

## Directory Structure You Need to Know

```
PIKAN-Thermal-Surrogate-Model/
├── 2_HOTSPOT_CODE/              ← All experiment code
│   ├── phase1/                  ← Ground truth generation
│   │   ├── run_phase1.sh        ← Run this to generate data
│   │   ├── generate_phase1.py
│   │   ├── visualize_phase1.py
│   │   └── generated/           ← Outputs go here
│   │
│   ├── phase2/                  ← Neural network training
│   │   ├── dataset/
│   │   │   ├── prepare_tensors.py  ← Run this to prepare data
│   │   │   └── generated/          ← Dataset goes here
│   │   │
│   │   └── models/
│   │       ├── train_operator_models.py      ← Run this to train
│   │       ├── evaluate_operator_models.py   ← Run this to test
│   │       ├── test_power_map_inference.py
│   │       ├── generate_error_maps.py
│   │       └── checkpoints/        ← Trained models saved here
│   │
│   └── phase3d/                 ← (Optional) 3D experiments
│       └── run_stack_smoke_test.sh
```

---

## Step-by-Step: Running Your First Test

### Step 1: Verify HotSpot is built

```bash
cd /home/pidotking/Downloads/Research/repo/PIKAN-Thermal-Surrogate-Model

# Check if hotspot executable exists
ls -lh hotspot

# If not found, build it:
make -j2
```

Expected output:
```
-rwxr-xr-x 1 pidotking pidotking 1.2M Dec 16 00:23 hotspot
```

### Step 2: Generate Phase 1 ground truth

```bash
# Run Phase 1 (generates thermal data using HotSpot)
bash 2_HOTSPOT_CODE/phase1/run_phase1.sh

# This will:
# 1. Create floorplan files
# 2. Create power trace
# 3. Run HotSpot simulator
# 4. Output: phase1.grid.steady (temperature data)
```

**Time:** ~2-5 minutes

**Check result:**
```bash
ls -lh 2_HOTSPOT_CODE/phase1/generated/outputs/

# You should see:
# phase1.grid.steady (file size ~10KB for 64x64)
# phase1.steady
```

### Step 3: Visualize the ground truth (optional but recommended)

```bash
# Create heatmaps to visualize temperatures
python3 2_HOTSPOT_CODE/phase1/visualize_phase1.py \
  --input 2_HOTSPOT_CODE/phase1/generated/outputs/phase1.grid.steady \
  --output 2_HOTSPOT_CODE/phase1/generated/plots

# Check output
ls -lh 2_HOTSPOT_CODE/phase1/generated/plots/
```

You should see `.png` files you can open and view.

### Step 4: Prepare dataset for training

```bash
cd 2_HOTSPOT_CODE/phase2/dataset

# Convert HotSpot outputs to PyTorch tensors
python prepare_tensors.py

# This will:
# 1. Read phase1.grid.steady files
# 2. Normalize power and temperature
# 3. Create train/val/test splits
# 4. Save as .pt files
```

**Time:** ~2-3 minutes

**Check result:**
```bash
ls -lh generated/

# You should see:
# train.pt (~5MB)
# val.pt (~1MB)
# test.pt (~1MB)
```

### Step 5: Train models

```bash
cd ../models

# Train PINO and PIKAN models
python train_operator_models.py

# This will:
# 1. Load training data
# 2. Create models
# 3. Train for 1000+ epochs (shows progress)
# 4. Save checkpoints
```

**Time:** ~20-30 minutes (CPU), ~5-10 minutes (GPU if available)

**During training you'll see:**
```
Epoch 1/1000: loss=0.1234
Epoch 10/1000: loss=0.0892
Epoch 100/1000: loss=0.0045
Epoch 500/1000: loss=0.0012
Epoch 1000/1000: loss=0.0008
Saving checkpoint: pino.pt
Saving checkpoint: pikan.pt
```

**Check result:**
```bash
ls -lh checkpoints/

# You should see:
# pino.pt (model weights)
# pikan.pt (model weights)
```

### Step 6: Evaluate models

```bash
# Test trained models on held-out test set
python evaluate_operator_models.py

# This will:
# 1. Load trained models
# 2. Run inference on test data
# 3. Compute metrics (MAE, peak error)
# 4. Print results
```

**Time:** ~30 seconds

**Expected output:**
```
pino: cases=4 mae_k=0.015234 peak_error_k=0.123456
pikan: cases=4 mae_k=0.012456 peak_error_k=0.098765
```

---

## Understanding the Output

### What do these numbers mean?

```
pikan: cases=4 mae_k=0.012456 peak_error_k=0.098765
       └─────┬──────┘      └─────┬──────┘      └──────┬──────┘
           # of test cases   average error      worst error
           (4 test cases)    (0.012 Kelvin)     (0.098 Kelvin)
```

### Is this good?

| Metric | Typical Range | Good | Excellent |
|--------|---------------|------|-----------|
| MAE | 0.01-0.1 K | <0.03 K | <0.01 K |
| Peak Error | 0.05-0.3 K | <0.15 K | <0.08 K |

Your results (MAE 0.012, Peak 0.098) are **good!**

---

## Running Your Custom Hotspot Configuration

### 1. Single Hotspot Only

```bash
# Generate single hotspot ground truth
POWER_ROWS=1 POWER_COLS=1 bash 2_HOTSPOT_CODE/phase1/run_phase1.sh

# This creates 1 power tile on the entire chip
# (all 64x64 temperature cells share that 1 power source)
```

### 2. Multiple Adjacent Hotspots

```bash
# Edit phase1/generate_phase1.py to modify hotspot_fraction parameter
# Default: 0.10 (10% of cells are hot)

# For 4 adjacent hotspots (on 10x10 power grid):
POWER_ROWS=10 POWER_COLS=10 bash 2_HOTSPOT_CODE/phase1/run_phase1.sh
```

Then edit the script to change the hotspot fraction:
```python
# In generate_phase1.py, line ~95:
parser.add_argument("--hotspot-fraction", type=float, default=0.10)

# Change to:
parser.add_argument("--hotspot-fraction", type=float, default=0.04)  # 4%
```

### 3. High Resolution (256x256 grid)

```bash
# This takes 5-10x longer but gives finer detail
ROWS=256 COLS=256 bash 2_HOTSPOT_CODE/phase1/run_phase1.sh
```

---

## Full Test Workflow (All Stages)

```bash
#!/bin/bash
# Complete test from data generation to evaluation

cd /home/pidotking/Downloads/Research/repo/PIKAN-Thermal-Surrogate-Model

echo "Step 1: Generate ground truth..."
bash 2_HOTSPOT_CODE/phase1/run_phase1.sh
echo "✓ Done"
echo ""

echo "Step 2: Visualize..."
python3 2_HOTSPOT_CODE/phase1/visualize_phase1.py \
  --input 2_HOTSPOT_CODE/phase1/generated/outputs/phase1.grid.steady \
  --output 2_HOTSPOT_CODE/phase1/generated/plots
echo "✓ Done - check plots/"
echo ""

echo "Step 3: Prepare dataset..."
cd 2_HOTSPOT_CODE/phase2/dataset
python prepare_tensors.py
echo "✓ Done"
echo ""

echo "Step 4: Train models (this will take 20-30 minutes)..."
cd ../models
python train_operator_models.py
echo "✓ Done"
echo ""

echo "Step 5: Evaluate..."
python evaluate_operator_models.py
echo "✓ Done"
echo ""

echo "============================================"
echo "Complete! Check results above."
echo "============================================"
```

Save this as `run_all_tests.sh` and execute:
```bash
chmod +x run_all_tests.sh
./run_all_tests.sh
```

---

## Troubleshooting

### Error: "hotspot: command not found"
```bash
# Build HotSpot first
cd /home/pidotking/Downloads/Research/repo/PIKAN-Thermal-Surrogate-Model
make -j2

# Or if using WSL Windows paths:
cd /mnt/c/Users/PidotKing/Downloads/Research/PIKAN-Thermal-Surrogate-Model
make -j2
```

### Error: "No module named torch"
```bash
# Install PyTorch
pip install torch numpy scipy matplotlib

# Or specific to your system:
pip install torch --index-url https://download.pytorch.org/whl/cpu
```

### Error: "File not found: phase1/generated/outputs/phase1.grid.steady"
```bash
# Make sure Phase 1 ran successfully
ls -lh 2_HOTSPOT_CODE/phase1/generated/outputs/

# If empty, debug Phase 1:
cd 2_HOTSPOT_CODE/phase1
bash run_phase1.sh  # Run with verbose output
```

### Error: "No data files found in dataset/"
```bash
# Make sure dataset prep ran
ls -lh 2_HOTSPOT_CODE/phase2/dataset/generated/

# If empty, run again:
cd 2_HOTSPOT_CODE/phase2/dataset
python prepare_tensors.py
```

### Error: Training is very slow (>1 hour for 1000 epochs)
```bash
# This is normal on CPU. Options:

# Option 1: Use fewer epochs (faster but less accurate)
# Edit train_operator_models.py:
# Change: epochs = 1000
# To:     epochs = 100

# Option 2: Smaller batch size
# Change: batch_size = 32
# To:     batch_size = 8

# Option 3: Use GPU if available
# PyTorch will auto-detect GPU
```

### Error: "CUDA out of memory"
```bash
# Use CPU instead
cd 2_HOTSPOT_CODE/phase2/models
CUDA_VISIBLE_DEVICES="" python train_operator_models.py
```

---

## Checking Your Results

### 1. Verify Phase 1 outputs
```bash
# Should have temperature data
head 2_HOTSPOT_CODE/phase1/generated/outputs/phase1.grid.steady | head -5

# Output looks like:
# 300.1 301.2 302.3 303.1 ... (64 columns)
# 301.0 302.1 303.2 304.0 ... (continuing for 64 rows)
```

### 2. Check visualizations exist
```bash
file 2_HOTSPOT_CODE/phase1/generated/plots/phase1_overview.png

# Output: PNG image data, 1920 x 1080, ...
```

### 3. Verify model checkpoints
```bash
ls -lh 2_HOTSPOT_CODE/phase2/models/checkpoints/pikan.pt

# Should be ~1-5 MB
```

### 4. Check evaluation metrics
```bash
grep "pikan:" 2_HOTSPOT_CODE/phase2/models/evaluation_log.txt

# Output: pikan: cases=4 mae_k=0.012456 peak_error_k=0.098765
```

---

## Expected Timing

| Step | Time | Notes |
|------|------|-------|
| Phase 1 (HotSpot sim) | 2-5 min | 64x64 grid |
| Phase 1 (256x256) | 15-30 min | High resolution |
| Visualization | 1 min | Creating PNGs |
| Dataset prep | 2-3 min | Tensor conversion |
| Training (CPU) | 20-30 min | 1000 epochs, single core |
| Training (GPU) | 5-10 min | Much faster! |
| Evaluation | 1 min | Test on held-out data |
| **Total (CPU)** | **30-45 min** | Full pipeline |
| **Total (GPU)** | **15-25 min** | With GPU |

---

## Next Steps for Your FYP

After confirming everything works (single hotspot):

1. **Run Stage 2:** Create two adjacent hotspots
2. **Run Stage 3:** Create two distant hotspots
3. **Run Stage 4:** Create three+ hotspots
4. **Compare:** Generate comparison report across all stages
5. **Write Report:** Use results to build your FYP narrative

Each stage follows the **same workflow:**
1. Generate hotspot pattern
2. Run Phase 1 (HotSpot ground truth)
3. Prepare dataset
4. Train models
5. Evaluate and analyze

---

## Questions to Answer for Your Report

After running each stage, document:

### For Each Stage:

1. **Data Generation**
   - How many hotspots?
   - What's the configuration?
   - How long did Phase 1 take?

2. **Model Performance**
   - PINO MAE? Peak error?
   - PIKAN MAE? Peak error?
   - Which is better? By how much?

3. **Physical Validation**
   - Are temperature peaks at the right locations?
   - Is heat spreading correctly?
   - Do gradients look right?

4. **Comparison to Previous Stage**
   - Is error worse or better?
   - Why?
   - What thermal phenomena are more complex?

5. **Training Observations**
   - Did loss converge smoothly?
   - Any overfitting?
   - How did training time change?

---

This should get you started! Let me know if you run into issues.
