# PIKAN Scripts - Detailed Breakdown

## Understanding What Each Script Does

This document explains every important script in the PIKAN project, line by line, so you understand the entire workflow.

---

## PHASE 1: Ground Truth Generation

### Script: `phase1/run_phase1.sh`

**Purpose:** Master script that orchestrates Phase 1 data generation

**What it does (line by line):**

```bash
#!/usr/bin/env bash
set -eu                    # Exit on any error, treat unset variables as errors

# Determine repository root directory
ROOT_DIR=$(CDPATH= cd -- "$(dirname -- "$0")/.." && pwd)

# Define output directory where results will be saved
CASE_DIR="$ROOT_DIR/phase1/generated"

# Allow customization via environment variables, with defaults
ROWS=${ROWS:-64}           # Grid resolution (default 64x64)
COLS=${COLS:-64}
POWER_ROWS=${POWER_ROWS:-10}   # Power tile resolution (default 10x10)
POWER_COLS=${POWER_COLS:-10}

# Step 1: Generate HotSpot configuration files
# This creates:
# - layer_X.flp (floorplan - power tile locations)
# - phase1.config (HotSpot settings)
# - phase1.ptrace (power trace - which tiles are hot)
# - phase1.lcf (layer config file)
python3 "$ROOT_DIR/phase1/generate_phase1.py" \
  --rows "$ROWS" --cols "$COLS" \
  --power-rows "$POWER_ROWS" --power-cols "$POWER_COLS" \
  --output "$CASE_DIR"

# Create outputs directory if it doesn't exist
mkdir -p "$CASE_DIR/outputs"

# Clean any previous outputs
rm -f "$CASE_DIR"/outputs/*

# Step 2: Run HotSpot thermal simulator
# Input: Configuration files created in Step 1
# Output: Temperature grids and block temperatures
cd "$CASE_DIR"
"$ROOT_DIR/hotspot" \
  -c "$CASE_DIR/phase1.config" \
  -p "$CASE_DIR/phase1.ptrace" \
  -grid_layer_file "$CASE_DIR/phase1.lcf" \
  -model_type grid \
  -grid_steady_file "$CASE_DIR/outputs/phase1.grid.steady" \
  -steady_file "$CASE_DIR/outputs/phase1.steady"

echo "Phase 1 ground truth written to $CASE_DIR/outputs"
```

**Usage Examples:**

```bash
# Default smoke test (64x64 grid, 10x10 power tiles)
bash 2_HOTSPOT_CODE/phase1/run_phase1.sh

# High resolution (256x256 grid) - takes 2-5 minutes
ROWS=256 COLS=256 bash 2_HOTSPOT_CODE/phase1/run_phase1.sh

# Customize power map (more hotspots)
POWER_ROWS=20 POWER_COLS=20 bash 2_HOTSPOT_CODE/phase1/run_phase1.sh

# Single hotspot
POWER_ROWS=1 POWER_COLS=1 bash 2_HOTSPOT_CODE/phase1/run_phase1.sh
```

---

### Script: `phase1/generate_phase1.py`

**Purpose:** Create all HotSpot input files

**Key Functions:**

```python
def hotspot_cells(rows, cols, fraction):
    """
    Calculate which power tiles should be hot.
    
    Args:
        rows, cols: Number of power tiles
        fraction: What fraction should be hot (default 0.10 = 10%)
    
    Returns:
        Set of tile indices that should have HIGH_POWER (2.0 mW)
    
    Example: 10x10 grid with 10% hotspots = 10 hot cells
    """
    target = max(1, round(rows * cols * fraction))
    start = (rows * cols - target) // 2
    return {index for index in range(start, start + target)}


def write_floorplan(path, rows, cols, width, height, layer):
    """
    Create HotSpot floorplan file (*.flp).
    
    Format for each line:
    block_name width height x_location y_location
    
    Example:
    L0_R0_C0 0.001 0.001 0.0 0.0
    L0_R0_C1 0.001 0.001 0.001 0.0
    
    This defines a grid of power cells that HotSpot will track.
    """
    cell_width = width / cols
    cell_height = height / rows
    with path.open("w", newline="\n") as file:
        for row in range(rows):
            for col in range(cols):
                name = f"L{layer}_R{row}_C{col}"  # Layer_Row_Col naming
                x = col * cell_width
                y = row * cell_height
                file.write(f"{name} {cell_width:.12g} {cell_height:.12g} "
                          f"{x:.12g} {y:.12g}\n")


def write_power_trace(path, rows, cols, layers, low_power, high_power, hotspot_fraction):
    """
    Create HotSpot power trace file (*.ptrace).
    
    Format:
    Line 1: Space-separated list of all block names
    Line 2: Space-separated list of power values for each block
    
    Example:
    L0_R0_C0 L0_R0_C1 L0_R0_C2 ... (all 100 blocks)
    0.0005 0.0005 0.002 0.0005 ... (each block's power in Watts)
    
    Key: Hotspot cells get HIGH_POWER (2.0 mW), others get LOW_POWER (0.5 mW)
    """
    cells = hotspot_cells(rows, cols, hotspot_fraction)
    # ... generates power values ...
```

**Output Files Created:**

| File | Purpose |
|------|---------|
| `layer_0.flp` | Floorplan for layer 0 (silicon) |
| `layer_1.flp` | Floorplan for TIM layer |
| `layer_2.flp` | Floorplan for layer 2 (silicon) |
| `layer_3.flp` | Floorplan for TIM layer |
| `layer_4.flp` | Floorplan for heat spreader/sink |
| `phase1.config` | HotSpot thermal solver settings |
| `phase1.ptrace` | Power distribution trace |
| `phase1.lcf` | Layer configuration file |

---

### Script: `phase1/visualize_phase1.py`

**Purpose:** Convert HotSpot `.steady` files to PNG heatmaps

**What it does:**

```python
# 1. Reads phase1.grid.steady file (tab-separated temperatures)
# 2. Reshapes into grid format (e.g., 64x64 or 256x256)
# 3. For each layer, creates heatmap PNG with temperature colors
# 4. Creates composite overview showing all layers
# 5. Records min/max/mean temperatures
```

**Usage:**

```bash
python3 phase1/visualize_phase1.py \
  --input phase1/generated/outputs/phase1.grid.steady \
  --output phase1/generated/plots
```

**Output Files:**

```
plots/
├── phase1_overview.png                    # All 5 layers combined
├── phase1_active_silicon_overview.png     # Only powered layers (0,2,4)
├── phase1_layer_0.png                     # Individual layer heatmaps
├── phase1_layer_1.png
├── phase1_layer_2.png
├── phase1_layer_3.png
├── phase1_layer_4.png
├── temperature_range.txt                  # Min/max temperatures
└── overview_layout.txt                    # Layer arrangement info
```

---

## PHASE 2: Neural Network Training

### Script: `phase2/block/build_block.py`

**Purpose:** Create different hotspot pattern configurations

**What it does:**

This script doesn't execute automatically. It's a **utility to manually create different power patterns**. You use it like this:

```python
# Example: Create single hotspot pattern
from build_block import create_single_hotspot
power_map = create_single_hotspot(grid_size=64)
# Returns 64x64 array with 1 hot cell at center

# Example: Create two adjacent hotspots
from build_block import create_two_adjacent
power_map = create_two_adjacent(grid_size=64)
# Returns 64x64 array with 2 adjacent hot cells

# Example: Create two distant hotspots
from build_block import create_two_distant
power_map = create_two_distant(grid_size=64)
# Returns 64x64 array with 2 far-apart hot cells
```

**Key functions:**
- `create_single_hotspot()` - 1 hot cell
- `create_two_adjacent()` - 2 touching hot cells
- `create_two_distant()` - 2 far-apart hot cells
- `create_three_hotspots()` - 3+ hot cells

---

### Script: `phase2/dataset/generate_dataset.sh`

**Purpose:** Master script to create training dataset

**What it does:**

```bash
# 1. For each hotspot pattern:
#    a. Run HotSpot to get ground truth temperatures
#    b. Store outputs in dataset/generated/

# 2. Creates multiple cases:
#    - 100+ different power patterns
#    - Each with corresponding temperature output
#    
# 3. Splits into train/val/test sets:
#    - 80% training
#    - 10% validation
#    - 10% testing
```

**Usage:**

```bash
cd phase2/dataset
bash generate_dataset.sh
```

---

### Script: `phase2/dataset/prepare_tensors.py`

**Purpose:** Convert HotSpot outputs to PyTorch tensors for neural network training

**What it does:**

```python
# INPUT: phase1.grid.steady files (raw HotSpot temperature grids)
# PROCESS:
#   1. Read all HotSpot simulation results
#   2. Extract power maps (which cells are hot)
#   3. Extract temperature grids
#   4. Normalize:
#      power = power_values / 5e-4 (scale down to -1 to 1 range)
#      temperature = (temp - 318.0) / 10.0 (center and scale)
#   5. Convert to PyTorch tensors
#   6. Split into train/val/test
#   
# OUTPUT: PyTorch dataset files
#   - train.pt (training data)
#   - val.pt (validation data)
#   - test.pt (test data)
```

**Usage:**

```bash
cd phase2/dataset
python prepare_tensors.py
```

**Why normalization?**
- Neural networks train better on data in range [-1, 1]
- Offset by 318K: typical ambient is ~300K, so delta-T is small
- Scale by 10: temperature range is typically ±10K, so scaled to [-1, 1]
- Power scale by 5e-4: converts milliwatts to network-friendly range

---

### Script: `phase2/models/train_operator_models.py`

**Purpose:** Train PINO and PIKAN models on the prepared dataset

**What it does (high level):**

```python
# STEP 1: Load dataset
#   power_train, temp_train = load training data
#   power_val, temp_val = load validation data

# STEP 2: Create model (choose PINO or PIKAN)
#   model = OperatorModel(activation=MLPActivation)   # PINO
#   model = OperatorModel(activation=KANActivation)   # PIKAN

# STEP 3: Define loss function (combines data + physics)
#   loss = prediction_error + physics_residual_loss

# STEP 4: Training loop for 1000+ epochs
#   for epoch in range(epochs):
#       for batch in training_data:
#           forward pass: prediction = model(power)
#           compute loss
#           backward pass: backprop gradients
#           update weights using optimizer
#       
#       # Validate on held-out validation set
#       val_loss = compute_on_validation_data()
#       if val_loss improved:
#           save checkpoint

# STEP 5: Save final model
#   torch.save(model.state_dict(), "pino.pt")
#   torch.save(model.state_dict(), "pikan.pt")
```

**Key Model Architecture:**

```
Input Power Map (1 channel, 64x64)
    ↓
Lift: Conv2d(1 → 16 channels)
    ↓
Block 1:
    ├─ SpectralConv2d (Fourier transform operations)
    ├─ PointwiseConv2d (1x1 convolution)
    └─ Activation (MLP or KAN)
    ↓
Block 2:
    ├─ SpectralConv2d
    ├─ PointwiseConv2d
    └─ Activation
    ↓
Project: Conv2d (16 → 1 channel) + GELU + Conv2d
    ↓
Output Temperature Map (1 channel, 64x64)
```

**What's Different About KAN vs MLP Activation?**

```python
# MLP Activation (PINO)
class MLPActivation(nn.Module):
    def forward(self, x):
        return GELU(Conv2d(x))  # Fixed activation function

# KAN Activation (PIKAN)
class KANActivation(nn.Module):
    def forward(self, x):
        scaled = tanh(x)
        # Compute distance to learnable spline knots
        distance = (scaled - self.centers).abs()
        # Soft radial basis functions
        basis = ReLU(1.0 - distance * (num_knots - 1))
        # Learned combination of basis functions
        nonlinear = basis @ self.coefficients
        return Conv2d(x) + nonlinear  # Learnable activation shape
```

**KAN is better because:**
- Splines can adapt to sharp thermal gradients
- More expressive than fixed activations
- Better extrapolates to unseen power patterns

**Physics Loss:**

The loss function enforces the heat equation:

```python
# Standard prediction loss
L_pred = MSE(prediction, ground_truth)

# Physics residual loss (heat equation)
# ρ*c*∂T/∂t = ∇²T + Q (steady state: ∂T/∂t = 0)
# In 2D: 0 = ∂²T/∂x² + ∂²T/∂y² + Q
L_physics = compute_laplacian_residual(prediction)

# Combined loss
L_total = L_pred + λ * L_physics  # λ is physics weight
```

**Usage:**

```bash
cd phase2/models

# Train and save checkpoints
python train_operator_models.py

# This creates:
# - checkpoints/pino.pt
# - checkpoints/pikan.pt
# - Logs showing loss evolution
```

**What to look for in training:**
- Loss should decrease over epochs
- Validation loss should not diverge (overfitting check)
- Physics loss should trend toward zero
- Final MAE should be < 0.05 K

---

### Script: `phase2/models/evaluate_operator_models.py`

**Purpose:** Test trained models on held-out test set

**What it does:**

```python
# STEP 1: Load test data
power_test, temp_ground_truth, num_cases = load_split("test.pt")

# STEP 2: For each model (PINO and PIKAN):
for model_name, activation in [("pino", MLPActivation), 
                                ("pikan", KANActivation)]:
    
    # Load pre-trained model
    model = OperatorModel(activation)
    model.load_state_dict(torch.load(f"{model_name}.pt"))
    model.eval()  # Disable dropout/batch norm during evaluation
    
    # STEP 3: Run inference on test data
    with torch.no_grad():  # Don't compute gradients (faster)
        prediction = model(power_test)
    
    # STEP 4: Compute metrics
    mae = mean_absolute_error(prediction, temp_ground_truth)
    peak_error = max_absolute_error(prediction, temp_ground_truth)
    
    # STEP 5: Report results
    print(f"{model_name}: mae_k={mae:.6f} peak_error_k={peak_error:.6f}")
```

**Metrics Explained:**

| Metric | Meaning | Good Value |
|--------|---------|-----------|
| **MAE** | Average prediction error across all cells | < 0.05 K |
| **Peak Error** | Worst single cell prediction | < 0.3 K |
| **RMSE** | Root mean squared error (punishes large errors) | < 0.1 K |

**Usage:**

```bash
cd phase2/models
python evaluate_operator_models.py

# Output:
# pino: cases=4 mae_k=0.015234 peak_error_k=0.123456
# pikan: cases=4 mae_k=0.012456 peak_error_k=0.098765
```

---

### Script: `phase2/models/test_power_map_inference.py`

**Purpose:** Run the trained model on custom power maps and visualize results

**What it does:**

```python
# STEP 1: Load trained model
model = OperatorModel(activation=KANActivation)
model.load_state_dict(torch.load("checkpoints/pikan.pt"))

# STEP 2: Create a test case (or load from dataset)
power_map = torch.randn(1, 1, 64, 64)  # Random or specific pattern

# STEP 3: Run inference
with torch.no_grad():
    temperature_prediction = model(power_map)

# STEP 4: (If ground truth available) Compare to HotSpot
temperature_ground_truth = load_hotspot_output("path/to/phase1.grid.steady")

# STEP 5: Compute error metrics
error = abs(temperature_prediction - temperature_ground_truth)
print(f"MAE: {error.mean():.6f} K")
print(f"Peak: {error.max():.6f} K")

# STEP 6: Visualize side-by-side
# - Input power map
# - Predicted temperature
# - Ground truth temperature
# - Difference map
```

**Usage:**

```bash
cd phase2/models
python test_power_map_inference.py

# Shows visualization of inference vs ground truth
```

---

## PHASE 3D: 3D Stacked IC (Extension)

### Script: `phase3d/run_stack_smoke_test.sh`

**Purpose:** Test 3D thermal simulation on a simple two-tier stack

**What it does:**

```bash
# STEP 1: Generate 3D stack configuration
#   - 2 silicon layers (active)
#   - 1 TIM layer (between)
#   - Plus package layers (heat spreader/sink)

# STEP 2: Run HotSpot in 3D mode
#   - Computes 3D heat flow
#   - Outputs per-layer temperature grids

# STEP 3: Validate outputs
#   - Check all 5 layers exist
#   - Verify temperatures are physical
#   - Report min/max per layer
```

**Usage:**

```bash
# Default: Hot on lower tier
bash phase3d/run_stack_smoke_test.sh

# Output in: phase3d/smoke_test/

# Move hot tile to upper tier
OUTPUT_DIR="$PWD/phase3d/smoke_test_upper" HOT_TIER=1 \
  bash phase3d/run_stack_smoke_test.sh

# Output in: phase3d/smoke_test_upper/
```

---

## Utility Scripts

### `phase2/block/check_hotspot_location.py`

Verifies that HotSpot correctly places hot cells where you specified.

```bash
cd phase2/block
python check_hotspot_location.py --input path/to/outputs/

# Checks:
# - Does floorplan match config?
# - Are hot cells where expected?
# - Are temperature peaks at hot cells?
```

### `phase2/block/check_ptrace.py`

Validates power trace file format and values.

```bash
python check_ptrace.py --input phase1/generated/phase1.ptrace

# Checks:
# - All blocks listed
# - Power values reasonable (0-10 mW range)
# - Hotspots have high power
```

### `phase2/models/generate_error_maps.py`

Creates visualization of prediction errors.

```bash
python generate_error_maps.py

# Creates:
# - error_map.png (shows where model is wrong)
# - error_histogram.png (error distribution)
# - comparison_grid.png (prediction vs ground truth)
```

---

## Complete Workflow Command Sequence

```bash
cd /home/pidotking/Downloads/Research/repo/PIKAN-Thermal-Surrogate-Model

# =================
# PHASE 1: Get data
# =================
echo "Generating Phase 1 ground truth..."
bash 2_HOTSPOT_CODE/phase1/run_phase1.sh

# Visualize to verify
echo "Visualizing results..."
python3 2_HOTSPOT_CODE/phase1/visualize_phase1.py \
  --input 2_HOTSPOT_CODE/phase1/generated/outputs/phase1.grid.steady \
  --output 2_HOTSPOT_CODE/phase1/generated/plots

# =======================
# PHASE 2: Train models
# =======================
echo "Preparing dataset..."
cd 2_HOTSPOT_CODE/phase2/dataset
python prepare_tensors.py

echo "Training models..."
cd ../models
python train_operator_models.py

echo "Evaluating models..."
python evaluate_operator_models.py

echo "Running inference test..."
python test_power_map_inference.py

echo "Generating error analysis..."
python generate_error_maps.py

# =======================
# PHASE 3D: (Optional)
# =======================
echo "Running 3D smoke test..."
cd ../..
bash 2_HOTSPOT_CODE/phase3d/run_stack_smoke_test.sh

echo "Done! Check results in:"
echo "  - 2_HOTSPOT_CODE/phase1/generated/plots/ (Phase 1 heatmaps)"
echo "  - 2_HOTSPOT_CODE/phase2/models/checkpoints/ (Trained models)"
echo "  - 2_HOTSPOT_CODE/phase2/models/results/ (Evaluation results)"
```

---

## Debugging Guide

### Problem: HotSpot not found
```bash
make -j2  # Build HotSpot
```

### Problem: Python module not found
```bash
pip install -r 3_PYTHON_SCRIPTS/requirements.txt
```

### Problem: Dataset preparation fails
```bash
# Ensure Phase 1 outputs exist
ls 2_HOTSPOT_CODE/phase1/generated/outputs/

# If empty, run Phase 1 first
bash 2_HOTSPOT_CODE/phase1/run_phase1.sh
```

### Problem: Model checkpoint not found
```bash
# Checkpoint should be created during training
python 2_HOTSPOT_CODE/phase2/models/train_operator_models.py
ls 2_HOTSPOT_CODE/phase2/models/checkpoints/
```

### Problem: Visualization fails
```bash
# Check output directory exists
mkdir -p 2_HOTSPOT_CODE/phase1/generated/plots

# Verify input file
ls -lh 2_HOTSPOT_CODE/phase1/generated/outputs/phase1.grid.steady
```

---

This guide should give you complete understanding of every step!
