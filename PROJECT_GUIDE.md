# PIKAN Thermal Surrogate Model - Project Guide

## Project Overview

**What is PIKAN?**
PIKAN stands for **Physics-Informed Kolmogorov-Arnold Networks**. It's a neural network-based surrogate model that predicts 3D thermal hotspots in integrated circuits (ICs) much faster than traditional HotSpot thermal simulators.

**Key Achievement:** 
- 170x speedup over HotSpot simulations
- Maintains accuracy within 0.25% of ground truth
- Energy efficient: 2000x lower energy per prediction

## Project Structure

```
PIKAN-Thermal-Surrogate-Model/
├── 2_HOTSPOT_CODE/              # Main experimental phases
│   ├── phase1/                  # Single hotspot generation (ground truth)
│   ├── phase2/                  # Neural network training (2D)
│   └── phase3d/                 # 3D stacked IC experiments
├── 3_PYTHON_SCRIPTS/            # Utility scripts
└── 0_README/                    # Quick-start guides
```

## Detailed Workflow: From Data to Predictions

### Phase 1: Synthetic Thermal Ground Truth Generation

**Purpose:** Generate training data using HotSpot thermal simulator

**What it does:**
1. Creates a virtual 3D IC with:
   - Chip footprint: 1.0 mm × 1.0 mm
   - 3 powered silicon layers + 2 TIM (Thermal Interface Material) layers
   - 10 × 10 power tiles per layer (not all powered - only hotspots)
   - Default background power: 0.5 mW
   - Hotspot power: 2.0 mW
   
2. Runs HotSpot simulator to compute steady-state 3D temperatures
3. Outputs temperature grids (64×64 or 256×256 resolution)

**Key Script:** `phase1/generate_phase1.py`
```python
# This script creates:
# - layer_X.flp: Floorplan files (power tile locations)
# - phase1.config: HotSpot configuration
# - phase1.ptrace: Power trace (which tiles are hot)
# - phase1.lcf: Layer configuration file
```

**How to Run Phase 1:**
```bash
cd /home/pidotking/Downloads/Research/repo/PIKAN-Thermal-Surrogate-Model

# Quick smoke test (64x64 grid)
bash 2_HOTSPOT_CODE/phase1/run_phase1.sh

# High resolution (256x256 grid) - takes longer
ROWS=256 COLS=256 bash 2_HOTSPOT_CODE/phase1/run_phase1.sh

# Customize power map resolution (independent of grid resolution)
POWER_ROWS=20 POWER_COLS=20 bash 2_HOTSPOT_CODE/phase1/run_phase1.sh
```

**What Phase 1 produces:**
```
phase1/generated/outputs/
├── phase1.grid.steady      # Per-grid-cell temperatures (the main output)
└── phase1.steady           # Block-level temperatures
```

**Visualization:**
```bash
python3 2_HOTSPOT_CODE/phase1/visualize_phase1.py \
  --input 2_HOTSPOT_CODE/phase1/generated/outputs/phase1.grid.steady \
  --output 2_HOTSPOT_CODE/phase1/generated/plots
```

This creates PNGs showing temperature heatmaps for each layer.

---

### Phase 2: Neural Network Training (2D Case)

**Purpose:** Train PINO/PIKAN models to learn thermal prediction from power maps

**Key Concepts:**
- **Input:** Power map (which chips are hot, power distribution)
- **Output:** Temperature field (predicted thermal distribution)
- **Model Comparison:**
  - **PINO:** Physics-Informed Neural Operator (uses fixed MLP activations)
  - **PIKAN:** Physics-Informed KAN (uses learnable spline-based KANs)
  - PIKAN performs better on sharp thermal gradients and extrapolation

**Key Scripts in phase2/:**

#### 1. `block/build_block.py` - Define hotspot patterns
Creates different hotspot configurations:
- Single hotspot (centered)
- Two adjacent hotspots
- Two distant hotspots
- Multiple hotspots

**What it does:**
- Takes base layout and specifies which cells have high power
- Generates floorplan files for HotSpot

#### 2. `dataset/prepare_tensors.py` - Convert HotSpot outputs to neural network tensors
Converts raw HotSpot `.steady` files into PyTorch tensors:
- Normalizes power (divided by 5e-4)
- Normalizes temperature (offset by 318K, scaled by 10)
- Converts to format compatible with neural operators

**Run data preparation:**
```bash
cd /home/pidotking/Downloads/Research/repo/PIKAN-Thermal-Surrogate-Model/2_HOTSPOT_CODE/phase2/dataset
python prepare_tensors.py
```

#### 3. `models/train_operator_models.py` - Train the models

**Key configuration:**
```python
POWER_SCALE = 5e-4           # Normalize power input
TEMPERATURE_OFFSET = 318.0   # Reference temperature (Kelvin)
TEMPERATURE_SCALE = 10.0     # Temperature scaling
DOMAIN_WIDTH_M = 11.04e-6    # Physical domain size
DOMAIN_HEIGHT_M = 3.2e-6
CELL_PITCH_X_M = 1.38e-6     # Spacing between cells
CELL_PITCH_Y_M = 2.72e-6
FRONT_END_THICKNESS_M = 3e-7 # Layer thickness for physics
```

**Model Architecture:**
```
Input (Power Map) 
  ↓
Lift (expand to 16 channels)
  ↓
Spectral Conv Block 1 (Fourier-based operations)
  ↓
Activation (MLP for PINO, KAN for PIKAN)
  ↓
Spectral Conv Block 2
  ↓
Activation
  ↓
Project (reduce to 1 channel)
  ↓
Output (Temperature Prediction)
```

**Training Process:**
1. Split data into train/val/test
2. Use physics-informed loss combining:
   - Prediction accuracy loss
   - Heat equation residual loss (enforces physics)
3. Train for multiple epochs with 8 different random seeds

**Run training:**
```bash
cd /home/pidotking/Downloads/Research/repo/PIKAN-Thermal-Surrogate-Model/2_HOTSPOT_CODE/phase2/models

# Train and save checkpoints
python train_operator_models.py

# Outputs saved to: checkpoints/pino.pt and checkpoints/pikan.pt
```

#### 4. `models/evaluate_operator_models.py` - Test trained models

Tests the trained models on held-out test data and reports:
- **MAE (Mean Absolute Error):** Average prediction error across all cells
- **Peak Error:** Maximum prediction error at hotspot locations

**Run evaluation:**
```bash
cd /home/pidotking/Downloads/Research/repo/PIKAN-Thermal-Surrogate-Model/2_HOTSPOT_CODE/phase2/models
python evaluate_operator_models.py

# Output example:
# pino: cases=4 mae_k=0.015234 peak_error_k=0.123456
# pikan: cases=4 mae_k=0.012456 peak_error_k=0.098765
```

#### 5. `models/test_power_map_inference.py` - Run inference on new power maps

Inference script that:
- Takes a custom power map
- Runs through trained model
- Returns predicted temperature field
- Compares against HotSpot ground truth (if available)

**Run inference test:**
```bash
cd /home/pidotking/Downloads/Research/repo/PIKAN-Thermal-Surrogate-Model/2_HOTSPOT_CODE/phase2/models
python test_power_map_inference.py
```

---

### Phase 3D: 3D Stacked IC Experiments (Optional Extension)

**Purpose:** Extend to actual 3D stacked ICs with multiple active layers

**What it does:**
1. Creates multi-tier stack (e.g., 2 silicon layers + 1 TIM layer)
2. Runs 3D HotSpot simulations
3. Trains 3D versions of PIKAN/PINO
4. Evaluates thermal predictions in 3D

**Run Phase 3D smoke test:**
```bash
cd /home/pidotking/Downloads/Research/repo/PIKAN-Thermal-Surrogate-Model
bash 2_HOTSPOT_CODE/phase3d/run_stack_smoke_test.sh

# Move hot tile to upper tier
OUTPUT_DIR="$PWD/2_HOTSPOT_CODE/phase3d/smoke_test_upper" HOT_TIER=1 \
  bash 2_HOTSPOT_CODE/phase3d/run_stack_smoke_test.sh
```

---

## Suggested Testing Strategy (Hotspot Progression)

Based on your requirement to increase complexity incrementally:

### Stage 1: Single Hotspot
- Test with 1 hot cell
- Simplest baseline case
- Quickest to run

**Configuration:**
```bash
# In phase2/block/build_block.py or generate phase1 with fraction=0.01
python phase1/generate_phase1.py --hotspot-fraction 0.01
```

### Stage 2: Two Adjacent Hotspots
- Test with 2 horizontally/vertically adjacent hot cells
- Tests local thermal coupling
- Medium complexity

**Configuration:**
```bash
# Manually modify phase1/generate_phase1.py to place 2 adjacent cells
# Or create in phase2/block/build_block.py
```

### Stage 3: Two Distant Hotspots
- Test with 2 hot cells far apart
- Tests long-range thermal propagation
- More complex thermal interactions

### Stage 4: Three or More Hotspots
- Multiple hotspots for realistic IC behavior
- Full complexity of thermal management

### Stage 5: Conclusion & Report
- Compare all stages
- Document performance improvements
- Report speedup vs HotSpot
- Analyze accuracy metrics

---

## Running a Complete Test Cycle

### Full Workflow Example:

```bash
cd /home/pidotking/Downloads/Research/repo/PIKAN-Thermal-Surrogate-Model

# Step 1: Generate Phase 1 ground truth (single hotspot, 64x64 grid)
echo "=== Generating Phase 1 ground truth ==="
bash 2_HOTSPOT_CODE/phase1/run_phase1.sh

# Step 2: Visualize Phase 1
echo "=== Visualizing Phase 1 ==="
python3 2_HOTSPOT_CODE/phase1/visualize_phase1.py \
  --input 2_HOTSPOT_CODE/phase1/generated/outputs/phase1.grid.steady \
  --output 2_HOTSPOT_CODE/phase1/generated/plots
echo "Check: 2_HOTSPOT_CODE/phase1/generated/plots/phase1_overview.png"

# Step 3: Prepare dataset for training
echo "=== Preparing dataset tensors ==="
cd 2_HOTSPOT_CODE/phase2/dataset
python prepare_tensors.py

# Step 4: Train models
echo "=== Training PINO and PIKAN ==="
cd ../models
python train_operator_models.py

# Step 5: Evaluate models
echo "=== Evaluating trained models ==="
python evaluate_operator_models.py

# Step 6: Run inference test
echo "=== Running inference test ==="
python test_power_map_inference.py

# Step 7: Generate error analysis
echo "=== Generating error maps ==="
python generate_error_maps.py
```

---

## Key Metrics to Report

After each stage, document:

1. **Data Generation Time**
   - How long did HotSpot simulation take?
   
2. **Training Metrics**
   - Training loss convergence
   - Validation accuracy
   
3. **Inference Performance**
   - MAE (Mean Absolute Error) in Kelvin
   - Peak Error (worst-case prediction error)
   - Inference time (ms vs HotSpot seconds)
   
4. **Physical Validation**
   - Heat balance check (energy conservation)
   - Temperature gradient verification
   
5. **Comparison: PINO vs PIKAN**
   - Which performs better for each hotspot configuration?
   - Why? (Sharp gradients? Complex patterns?)

---

## Important Configuration Parameters

### Physics Parameters
```python
DOMAIN_WIDTH_M = 11.04e-6          # Chip width in meters
DOMAIN_HEIGHT_M = 3.2e-6           # Chip height in meters
CELL_PITCH_X_M = 1.38e-6           # Inter-cell spacing X
CELL_PITCH_Y_M = 2.72e-6           # Inter-cell spacing Y
FRONT_END_THICKNESS_M = 3e-7       # Silicon thickness
FRONT_END_CONDUCTIVITY = 100.0     # Silicon thermal conductivity
```

### Normalization Scales
```python
POWER_SCALE = 5e-4                 # Power in mW → normalized units
TEMPERATURE_OFFSET = 318.0         # Ambient temp (Kelvin)
TEMPERATURE_SCALE = 10.0           # Temperature range scaling
```

### Model Architecture
```python
width = 16                          # Number of channels in network
modes_y = 12, modes_x = 24         # Spectral modes (Fourier basis)
knots = 8                           # Spline knots for KAN
```

---

## Troubleshooting

### HotSpot not found
```bash
# Build HotSpot first
cd /home/pidotking/Downloads/Research/repo/PIKAN-Thermal-Surrogate-Model
make -j2
```

### PyTorch/CUDA issues
```bash
# Install CPU version
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu

# Or for GPU (if available)
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

### Dataset not found
```bash
# Make sure generate_dataset.sh has been run
cd 2_HOTSPOT_CODE/phase2/dataset
bash generate_dataset.sh
```

---

## Expected Outputs for Your Report

By following this incremental approach (1→2→3 hotspots), you'll be able to demonstrate:

1. **Scalability**: How model performance changes with complexity
2. **Physics Correctness**: Proper heat propagation between hotspots
3. **Accuracy vs Speed Trade-off**: Why neural surrogates are valuable
4. **Generalization**: Performance on unseen power patterns

This structure makes the report much more comprehensive and shows thorough validation.
