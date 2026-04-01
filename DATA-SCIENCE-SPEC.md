# DataScript Data Science Specification

**Version:** 0.1 (Draft)
**Date:** 2026-03-31
**Status:** Design phase — pre-implementation
**Companion to:** `SPEC.md` (core platform spec)

---

## Table of Contents

1. [Relationship to the Core Platform](#1-relationship-to-the-core-platform)
2. [Leveraging the JS/CSS Ecosystem](#2-leveraging-the-jscss-ecosystem)
3. [The Linear Algebra Question](#3-the-linear-algebra-question)
4. [Common Runtime IR](#4-common-runtime-ir)
5. [Language Syntax: Data Manipulation](#5-language-syntax-data-manipulation)
6. [Language Syntax: Statistics](#6-language-syntax-statistics)
7. [Language Syntax: Plotting (Grammar of Graphics)](#7-language-syntax-plotting-grammar-of-graphics)
8. [Language Syntax: Machine Learning](#8-language-syntax-machine-learning)
9. [Language Syntax: Deep Learning](#9-language-syntax-deep-learning)
10. [Language Syntax: AI Programming (Semantic Graphs)](#10-language-syntax-ai-programming-semantic-graphs)
11. [Language Syntax: Hybrid Compute Graphs](#11-language-syntax-hybrid-compute-graphs)
12. [The JavaScript Surface](#12-the-javascript-surface)
13. [Notebook Architecture](#13-notebook-architecture)
14. [Implementation Strategy](#14-implementation-strategy)

---

## 1. Relationship to the Core Platform

The data science capabilities of DataScript are **libraries within the larger platform**, not a separate system. They build on the proven infrastructure from `SPEC.md`:

```
┌─────────────────────────────────────────────────────────┐
│              DataScript Data Science Layer               │
│                                                          │
│  Data Manipulation │ Stats │ Plotting │ ML │ DL │ AI    │
│  ─────────────────────────────────────────────────────── │
│  Common Runtime IR (logical + physical plan)             │
│  ─────────────────────────────────────────────────────── │
│              DataScript Core Platform                    │
│                                                          │
│  Shard Bank │ WebGPU │ DuckDB │ Polars │ Rust Kernels   │
│  OPFS │ Workers │ Command Queue │ Vault │ Network        │
└─────────────────────────────────────────────────────────┘
```

### What the data science layer uses from the core

| Core Feature | Data Science Use |
|---|---|
| **Shard Bank** (SharedArrayBuffer) | Multi-GiB dataset storage, zero-copy worker access |
| **DuckDB-Wasm** | SQL execution, Parquet/CSV scanning, query planning |
| **Polars-Wasm** | DataFrame operations, grouping, joins (NOT linear algebra) |
| **Rust/Wasm Kernels** | Hot-path numerics: QR, crossproducts, custom aggregates |
| **WebGPU Buffer Bank** | GPU-accelerated matrix ops, deep learning, large model inference |
| **Web Workers** | Parallel compute distribution |
| **OPFS / Vault** | Model caching, dataset persistence, notebook state |
| **Command Queue** | Plot rendering, interactive UI |
| **Anti-throttling** | Long-running training jobs |
| **Graduated Resources** | Local-first compute with cloud overflow for heavy workloads |

### What the data science layer adds

| New Capability | Description |
|---|---|
| **Common Runtime IR** | Typed plan language that both DataScript cells and JS cells compile into |
| **Formula syntax** | `y ~ x1 + x2 + group` for model specification |
| **Grammar of graphics** | ggplot-like plotting as a first-class language construct |
| **Statistical modeling** | `lm`, `anova`, `glm`, feature recipes, diagnostics |
| **Deep learning blocks** | Keras-style model definitions with named tensor axes |
| **AI programming** | DSPy-style semantic signatures, modules, and optimization |
| **Hybrid compute graphs** | Mixed LLM + ML + deterministic + data pipelines with control flow |

---

## 2. Leveraging the JS/CSS Ecosystem

### Design principle

> DataScript does NOT replace the JS/CSS ecosystem. It leverages it as infrastructure while providing a better authoring surface.

### What we use from JS

| JS Ecosystem Component | How DataScript Uses It |
|---|---|
| **DuckDB-Wasm** | SQL engine underneath `scan`, `from`, SQL queries |
| **Polars-Wasm** | DataFrame engine underneath groupby/join/agg |
| **Vega-Lite / Observable Plot / Plotly** | Rendering backend for `plot` expressions |
| **CodeMirror / Monaco** | Editor integration (syntax highlighting, completions, hover) |
| **ONNX Runtime Web** | ML model inference backend |
| **Keras/JAX (via Wasm/WebGPU)** | Deep learning training backend |
| **Web Crypto** | Encryption primitives |
| **WebRTC** | P2P networking |

### What we use from CSS

DataScript's `Style` module (from `SPEC.md`) compiles to CSS Custom Properties. The plotting layer renders to standard DOM/Canvas/WebGPU. We do not reinvent the rendering pipeline.

### What we use from TypeScript

TypeScript is the **implementation language** for the DataScript compiler/runtime/editor tooling. Users write DataScript or plain JS — they are never required to write TypeScript. But the TS type system provides:

- Exhaustive IR node handling
- Typed builder APIs with autocomplete
- Schema validation for signatures and plot specs
- Safe refactoring as the language evolves

### The boundary

```
Users write:     DataScript cells  │  JS/TS cells  │  .md/.typst content
                        │                  │
                        ▼                  ▼
Compiles to:     Common Runtime IR (shared plan format)
                        │
                        ▼
Executes on:     DuckDB │ Polars │ Rust Kernels │ WebGPU │ ONNX │ LLM APIs
                        │
                        ▼
Renders via:     Vega-Lite │ Canvas │ WebGPU │ DOM (Command Queue)
```

---

## 3. The Linear Algebra Question

### Can Polars/DuckDB replace R's lm()/anova()?

**No.** Not as a drop-in replacement.

Polars and DuckDB are columnar dataframe/query engines. They have vectorized numeric operations (covariance, variance, dot products, `regr_slope`, `regr_intercept`), but these are building blocks, not a full linear-model stack.

R's `lm()` uses QR decomposition (via BLAS/LAPACK C code) by default. `anova()` then computes sequential F-tests from the fitted model. That is a specialized numerical workflow, not a generic dataframe operation.

### The DataScript approach: layered backends

```
User writes:          lm y ~ x1 + x2 + group
                           │
Compiles to IR:       ModelMatrix → QRDecompose → Solve → FitSummary
                           │
Physical plan:        ┌────┴──────────────────────────────┐
                      │                                    │
                      ▼                                    ▼
               Polars/DuckDB                        Rust/Wasm Kernels
               (design matrix                       (QR decomposition,
                construction,                        coefficient solve,
                factor encoding,                     residual computation,
                data prep)                           F-tests)
                      │                                    │
                      └────────────┬───────────────────────┘
                                   ▼
                           Shard Bank (shared memory)
```

**The split:**

| Task | Best Backend | Why |
|---|---|---|
| Data wrangling / filtering / joining | DuckDB or Polars | Fast columnar engines, SQL/dataframe semantics |
| Design matrix construction | Polars or custom kernel | Factor encoding, interactions, formula expansion |
| QR / Cholesky / crossproducts | **Custom Rust/Wasm kernels** | Dedicated dense linear algebra |
| Coefficient solve | **Custom Rust/Wasm kernels** | Numerical stability matters |
| ANOVA / F-tests / diagnostics | **Custom Rust/Wasm kernels** | Sequential SS computation |
| Large-scale matrix multiply | **WebGPU compute shaders** | GPU-accelerated when matrices are big enough |

### The BLAS/LAPACK question

Can BLAS/LAPACK run in the browser via Wasm?

**Yes.** OpenBLAS already works in Wasm (Pyodide ships it). Benchmarks show ~2–3× faster DGEMM than reference BLAS, though ~10× slower than native x86 OpenBLAS. BLIS (portable C99) is a particularly clean Wasm target.

**Our strategy:**

1. **Phase 1:** Custom Rust kernels for the operations we actually need (QR, crossproducts, solve, norms). Small, fast, no BLAS dependency.
2. **Phase 2:** Optional OpenBLAS/BLIS backend for users who need broader LAPACK coverage.
3. **Phase 3:** WebGPU compute for large matrix operations where GPU acceleration helps.

We do NOT port LAPACK wholesale as the organizing principle. We implement what we need, benchmark, and pull in BLAS only where it clearly wins.

### Browser-specific considerations

| Feature | Status (2026) |
|---|---|
| Wasm SIMD | Shipped (Chrome, Firefox, Safari). Enables vectorized operations. |
| Wasm threads | Shipped. Enables multi-threaded BLAS kernels via SharedArrayBuffer. |
| Wasm memory64 | Chrome 133+, Firefox 134+. Safari: not yet. Max 16 GiB per memory. |
| Wasm multiple memories | Part of Wasm 3.0. Aligns with our sharded design. |
| WebGPU compute | Chrome 113+. Our experiments proved 23 GiB usable VRAM. |

---

## 4. Common Runtime IR

Both DataScript cells and JS cells compile into the same **Common Runtime IR** — a typed plan language that the runtime optimizes and executes.

### Why a common IR

```
DataScript cell:                    JS cell:
  from sales                          ds.scan("sales.parquet")
    where region == "NA"                .where(ds.eq("region", "NA"))
    group by channel                    .groupBy("channel")
    summarize n = count()               .summarize({ n: ds.count() })
         │                                    │
         ▼                                    ▼
         └──────── Same Logical IR ───────────┘
                         │
                         ▼
                  Physical Planner
                         │
              ┌──────────┼──────────┐
              ▼          ▼          ▼
           DuckDB     Polars    Rust Kernel
```

### Two-layer design

**Logical IR:** What the computation means.
**Physical IR:** Where it runs, how data is laid out, whether it copies.

### IR Node Families (v1: 28 node kinds)

#### Source / Boundary
- `ScanParquet` — load a Parquet file
- `ScanCSV` — load a CSV file
- `ScanTable` — reference an in-memory table
- `SQLQuery` — raw SQL passthrough

#### Relational
- `Project` — select columns
- `Filter` — predicate-based row filtering
- `Derive` — compute new columns
- `GroupAgg` — group-by with aggregations
- `Join` — table joins
- `Sort` — ordering
- `Limit` — row limit

#### Materialization / Memory
- `ToArrow` — materialize as Arrow batches
- `ToShardBank` — route into shared memory shard bank
- `ToArena` — build contiguous Polars-friendly partition arenas

#### Distributed Execution
- `MapPartitions` — fan out across workers
- `Reduce` — merge worker results

#### Modeling / Statistics
- `ModelMatrix` — expand formula into design matrix
- `LMFit` — linear model fit (QR/Cholesky)
- `GLMFit` — generalized linear model
- `ANOVA` — analysis of variance table
- `Predict` — model predictions
- `Augment` — add fitted values, residuals to data

#### Plotting
- `PlotSpec` — grammar-of-graphics specification

#### AI / Semantic
- `Generate` — LLM generation (DSPy Predict)
- `Think` — LLM generation with implicit reasoning (DSPy ChainOfThought)
- `React` — tool-using agent loop (DSPy ReAct)
- `Retrieve` — semantic retrieval
- `Embed` — compute embeddings

#### ML / Tensor
- `MLPredict` — ML model inference (ONNX, Keras, sklearn-like)
- `MLTrain` — ML model training
- `KerasCall` — Keras/JAX model execution
- `OnnxCall` — ONNX Runtime inference

#### Deterministic Compute
- `JSFunction` — typed JavaScript function
- `RustKernel` — typed Rust/Wasm kernel

#### Control Flow (Region Nodes)
- `If` — conditional with then/else subgraphs
- `While` — loop with typed state and condition
- `ForEach` — iterate over a collection (parallelizable)
- `Map` — apply a subgraph to each element
- `Reduce` — combine results
- `Switch` — multi-branch routing
- `Retry` — retry with backoff
- `Parallel` — concurrent execution

### Expression IR

A tiny expression tree used in predicates, formulas, and conditions:

```
type Expr =
  | ["lit", value]           // literal
  | ["col", name]            // column reference
  | ["sym", name]            // symbol reference
  | ["call", fn, ...args]    // function call
  | ["eq", left, right]      // equality
  | ["gt", left, right]      // greater than
  | ["and", left, right]     // logical and
  | ["add", left, right]     // arithmetic
  | ["mul", left, right]
  | ["div", left, right]
  | ["cast", expr, type]     // type cast
```

### Value Kinds

Each node produces a typed result:

```
type ValueKind =
  | "Table"
  | "ArrowStream"
  | "ShardBankTable"
  | "ArenaTable"
  | "Matrix"
  | "Vector"
  | "Scalar"
  | "Model"
  | "PlotSpec"
  | "Text"
  | "Embedding"
  | "State"
  | "Tensor"
```

### Symbol Table

Cells share a notebook-level symbol table:

```json
{
  "symbols": {
    "sales": "n1",
    "daily_revenue": "n4",
    "fit": "n7",
    "anova_table": "n8"
  }
}
```

A JS cell can reference `fit.residuals` because `fit` resolves to the IR result.

### Physical Annotations

Every logical node can carry optional execution hints:

```json
{
  "physical": {
    "preferredBackend": ["duckdb", "rust-kernel"],
    "targetLayout": "shardbank",
    "partitioning": "by-shard",
    "maxWorkers": 4,
    "device": "webgpu"
  }
}
```

### Lowering Example: DataScript → IR

DataScript:
```
data = scan "sales.parquet"

stats = from data
  where status == "complete"
  group by channel
  summarize
    n = count()
    revenue = sum(price * quantity)

fit = lm revenue ~ channel data stats
anova_table = anova fit type 2
```

Logical IR:
```json
{
  "symbols": { "data": "n1", "stats": "n4", "fit": "n6", "anova_table": "n7" },
  "nodes": [
    { "id": "n1", "op": "ScanParquet", "path": "sales.parquet" },
    { "id": "n2", "op": "Filter", "input": "n1",
      "predicate": ["eq", ["col", "status"], ["lit", "complete"]] },
    { "id": "n3", "op": "GroupAgg", "input": "n2",
      "keys": [["col", "channel"]],
      "aggs": [
        ["count", null, "n"],
        ["sum", ["mul", ["col", "price"], ["col", "quantity"]], "revenue"]
      ]},
    { "id": "n4", "op": "ToArrow", "input": "n3" },
    { "id": "n5", "op": "ModelMatrix", "input": "n4",
      "formula": "revenue ~ channel" },
    { "id": "n6", "op": "LMFit", "input": "n5", "method": "qr" },
    { "id": "n7", "op": "ANOVA", "input": "n6", "type": 2 }
  ]
}
```

### Lowering Example: Same thing from JS

```javascript
const data = ds.scan("sales.parquet");
const stats = data
  .where(ds.eq("status", "complete"))
  .groupBy("channel")
  .summarize({
    n: ds.count(),
    revenue: ds.sum(ds.mul("price", "quantity")),
  });
const fit = ds.lm({ data: stats, formula: ds.formula`revenue ~ channel` });
const anovaTable = ds.anova(fit, { type: 2 });
```

**Produces the exact same IR.** The runtime doesn't know which language produced it.

---

## 5. Language Syntax: Data Manipulation

The data manipulation layer is the "dplyr / SQL / Polars" zone.

### Scan

```
# From file
data = scan "sales_2026.parquet"
data = scan "customers.csv"

# From URL
data = scan "https://data.org/public.parquet"
```

### From / Where / Derive / Group / Summarize / Arrange

```
daily_revenue =
  from sales
    where status == "complete" and region in ["NA", "EU"]

    derive
      day = date(order_ts)
      revenue = price * quantity
      is_new = customer_age_days <= 30

    group by day, channel
    summarize
      orders = count()
      units = sum(quantity)
      revenue = sum(revenue)
      avg_order_value = revenue / orders
      pct_new = mean(is_new)

    arrange day asc, revenue desc
```

### Join

```
enriched =
  from orders
    join customers on customer_id
    join products on product_id
    derive total = price * quantity
```

### Split

```
train, test =
  split data
    test_size 0.2
    stratify label
    seed 42
```

### Select / Rename / Distinct

```
subset =
  from data
    select name, age, city
    rename city -> location
    distinct
```

### Pipe-style chaining

Operations chain naturally — each verb takes the previous result as input:

```
result =
  from raw_data
    where age > 18
    derive decade = floor(age / 10) * 10
    group by decade
    summarize n = count(), avg_income = mean(income)
    arrange decade asc
```

---

## 6. Language Syntax: Statistics

### Formula Syntax

DataScript uses R-style formula syntax as a first-class language construct:

```
# Simple formula
y ~ x1 + x2

# With factors (categorical variables)
y ~ x1 + x2 + C(group)

# With interactions
y ~ x1 + x2 + x1:x2

# Full interaction
y ~ x1 * x2           # equivalent to x1 + x2 + x1:x2

# Intercept control
y ~ 0 + x1 + x2       # no intercept
y ~ 1 + x1 + x2       # explicit intercept (default)

# Transformations
log(y) ~ sqrt(x1) + x2 + I(x1^2)
```

### Linear Model

```
fit = lm log_price ~ sqft + bedrooms + age + neighborhood
        data housing
        method qr
```

Options: `method qr` (default), `method cholesky`.

### ANOVA

```
anova_table = anova fit type 2
```

Types: `1` (sequential), `2` (marginal), `3` (with contrasts).

### Generalized Linear Model

```
fit = glm survived ~ age + sex + class
        data titanic
        family binomial
        link logit
```

### Augment (Diagnostics)

```
augmented =
  augment fit
    keep housing
    add fitted, resid, std_resid, cooks_distance, hat_values
```

### Summary Statistics

```
# Descriptive stats
summary data

# Specific stats
stats =
  from data
    summarize
      mean_x = mean(x)
      sd_x = sd(x)
      median_x = median(x)
      iqr_x = iqr(x)
      cor_xy = cor(x, y)
      cov_xy = cov(x, y)
```

### Hypothesis Tests

```
# t-test
result = ttest x by group data data

# Chi-square
result = chisq_test x, y data data

# Correlation test
result = cor_test x, y data data method pearson
```

### Feature Recipe

```
x_train, y_train =
  features from train
    target churned

    numeric tenure_months, monthly_spend, tickets_last_90d
      impute median
      normalize zscore

    categorical plan_type, region
      impute "missing"
      one_hot

    derive spend_per_ticket = monthly_spend / max(tickets_last_90d, 1)
```

Apply to test data:
```
x_test, y_test =
  features from test
    use schema_of x_train
```

---

## 7. Language Syntax: Plotting (Grammar of Graphics)

Plotting is a **first-class language construct**, not an afterthought.

### Basic Plot

```
plot daily_revenue
  aes
    x = day
    y = revenue
    color = channel

  geom line
    width = 2

  geom point
    size = 2

  scale y = currency("USD")

  labs
    title = "Daily revenue by channel"
    subtitle = "Completed orders only"
    x = "Day"
    y = "Revenue"

  theme minimal
```

### Scatter Plot with Facets

```
plot augmented
  aes
    x = fitted
    y = resid
    color = neighborhood

  geom point
    alpha = 0.4

  geom hline
    y = 0
    linetype = dashed

  facet cols = neighborhood

  labs
    title = "Residuals vs fitted"
```

### Histogram

```
plot data
  aes x = age
  geom histogram bins = 30 fill = "steelblue"
  labs title = "Age distribution"
```

### Bar Chart with Error Bars

```
plot fold_change
  aes
    x = gene
    y = fold_change
    fill = group

  geom bar
    position = dodge

  geom errorbar
    ymin = fold_change - sem
    ymax = fold_change + sem

  labs
    title = "Relative Expression (ΔΔCt)"
    y = "Fold Change"
```

### Specialized Plots

```
# Manhattan plot (GWAS)
plot gwas_results
  geom manhattan
    chrom = chrom
    pos = pos
    p = p_value
    threshold = 5e-8

# QQ plot
plot gwas_results
  geom qq p = p_value

# Plate heatmap (96-well)
plot plate_data
  geom plate_heatmap
    rows = row
    cols = column
    value = absorbance
    format = 96

# Dose-response curve
plot dose_data
  geom dose_response
    x = concentration
    y = response
    model = four_parameter_logistic
    show_ic50 = true
```

### Live / Streaming Plots

```
# Real-time update from a simulation
plot live sim
  aes
    y = [kinetic_energy, potential_energy, total_energy]
  geom line
    window = 500
  labs title = "Energy Conservation"
```

### Rendering Backend

The `plot` construct compiles to a `PlotSpec` IR node. The runtime renders via the best available browser backend:

| Backend | When Used |
|---|---|
| **Vega-Lite** | Default for most standard plots |
| **Observable Plot** | Alternative lightweight backend |
| **Canvas 2D** | Large datasets (100K+ points) |
| **WebGPU** | Very large datasets (1M+ points), 3D |

The developer does not choose the backend. The runtime picks based on data size and plot type. Advanced users can override with `backend = "webgpu"`.

---

## 8. Language Syntax: Machine Learning

### Three Levels

**Level 1:** High-level fit/predict (sklearn-like):
```
model =
  fit classifier
    algorithm gradient_boosting
    inputs x_train
    labels y_train
    hyperparams
      n_estimators = 100
      max_depth = 6
      learning_rate = 0.1

pred = predict model on x_test

report =
  metrics pred against y_test
    include auc, accuracy, precision, recall, f1
```

**Level 2:** Pipeline with feature recipe:
```
pipeline =
  features from train
    target churned
    numeric tenure, spend impute median normalize zscore
    categorical plan, region one_hot

  fit classifier
    algorithm random_forest
    n_estimators 200

  cross_validate
    folds 5
    metric auc

pipeline
```

**Level 3:** Custom model with explicit matrix ops:
```
X = model_matrix data formula y ~ x1 + x2 + C(group)
beta = qr_solve(X.design, X.response)
fitted = X.design * beta
resid = X.response - fitted
```

### Supported Backends

| Algorithm | Browser Backend |
|---|---|
| Linear/logistic regression | Custom Rust/Wasm kernels |
| Random forest | Wasm-compiled implementation |
| Gradient boosting | XGBoost-Wasm or LightGBM-Wasm |
| SVM | Wasm-compiled libsvm |
| k-means, DBSCAN | Custom Rust/Wasm kernels |
| Neural networks | Keras/JAX via WebGPU (see §9) |
| Pre-trained models | ONNX Runtime Web |

---

## 9. Language Syntax: Deep Learning

### Design Philosophy

DataScript expresses deep learning at the level people sketch on a whiteboard:

- **Inputs** with named tensor axes
- **Blocks** that compose symbolically
- **Stacking** with `repeat`
- **Skip connections** as explicit wiring
- **Training** as a separate phase from architecture

### Named Tensor Axes

```
# Symbolic axis declarations
axes
  batch = *
  seq = 1024
  d_model = 768
  heads = 12
  d_ff = 3072
```

Inputs use named axes for readability:
```
input tokens: tensor<int>[batch, seq]
input mask: tensor<bool>[batch, seq]
```

### Reusable Modules

```
module encoder_block(x, mask, d_model = 256, heads = 8, ff = 1024, dropout = 0.1):
  a = self_attention x heads heads mask mask dropout dropout
  x = add_norm x a
  f = feed_forward x hidden ff activation gelu dropout dropout
  x = add_norm x f
  return x

module conv_block(x, filters):
  x = conv x filters filters kernel 3 padding same activation relu
  x = conv x filters filters kernel 3 padding same activation relu
  return x
```

### Transformer Encoder Classifier

```
model sentiment_transformer:
  input tokens: tensor<int>[batch, seq]
  input mask: tensor<bool>[batch, seq]
  output probs: tensor<float>[batch, 2]

  x = token_embedding tokens vocab 50000 dim 256
  x = positional_embedding x max_len 2048 mode learned

  x = repeat 6:
        encoder_block x, mask

  x = layer_norm x
  x = pool cls x
  probs = dense x units 2 activation softmax
```

### Decoder-Only Language Model

```
model mini_gpt:
  input tokens: tensor<int>[batch, seq]
  output logits: tensor<float>[batch, seq, vocab]

  let vocab = 50257
  let d_model = 768
  let n_heads = 12
  let d_ff = 3072
  let n_layers = 12

  x = token_embedding tokens vocab vocab dim d_model
  x = positional_embedding x max_len 2048 mode learned

  x = repeat n_layers:
        transformer_decoder_block x
          heads n_heads
          ff d_ff
          dropout 0.1
          causal true
          norm pre

  x = layer_norm x
  logits = lm_head x vocab vocab tie_weights true
```

### U-Net for Image Segmentation

```
model unet_segmentation:
  input image: tensor<float>[batch, height, width, 3]
  output mask: tensor<float>[batch, height, width, 1]

  # Encoder path
  e1 = conv_block image filters 64
  p1 = max_pool e1 size 2
  e2 = conv_block p1 filters 128
  p2 = max_pool e2 size 2
  e3 = conv_block p2 filters 256
  p3 = max_pool e3 size 2
  e4 = conv_block p3 filters 512
  p4 = max_pool e4 size 2

  # Bottleneck
  b = conv_block p4 filters 1024

  # Decoder path with skip connections
  d4 = upsample_concat b skip e4 filters 512
  d4 = conv_block d4 filters 512
  d3 = upsample_concat d4 skip e3 filters 256
  d3 = conv_block d3 filters 256
  d2 = upsample_concat d3 skip e2 filters 128
  d2 = conv_block d2 filters 128
  d1 = upsample_concat d2 skip e1 filters 64
  d1 = conv_block d1 filters 64

  mask = conv d1 filters 1 kernel 1 activation sigmoid
```

### Training (Separate from Architecture)

```
# Datasets
train_ds =
  dataset from train
    inputs tokens, mask
    labels label
    batch_size 64
    shuffle true

valid_ds =
  dataset from valid
    inputs tokens, mask
    labels label
    batch_size 64

# Compile
compiled =
  compile sentiment_transformer
    backend keras          # or onnx, jax, webgpu
    optimizer adamw lr 3e-4 weight_decay 1e-2
    loss cross_entropy
    metrics accuracy, auc
    mixed_precision true

# Train
history =
  fit compiled
    train train_ds
    valid valid_ds
    epochs 5
    early_stopping monitor valid_loss patience 2
```

### Fine-Tuning with LoRA

```
model support_classifier:
  input tokens: tensor<int>[batch, seq]
  input mask: tensor<bool>[batch, seq]
  output probs: tensor<float>[batch, 5]

  x =
    pretrained_transformer
      name mini_bert
      tokens tokens
      mask mask
      tune lora
      lora_rank 8
      lora_alpha 16

  x = pool cls x
  probs = dense x units 5 activation softmax
```

### Architecture Presets

For quick use without explicit layer composition:

```
# Compact transformer
logits =
  gpt_decoder
    tokens tokens
    vocab 50257
    size small

# Compact U-Net
mask =
  unet
    image image
    filters [64, 128, 256, 512]
    bottleneck 1024
    classes 1
```

### Browser Execution Strategy

| Task | Practical in Browser? | Backend |
|---|---|---|
| Small model inference | ✅ Very practical | ONNX/WebGPU/Wasm |
| CNN/U-Net inference | ✅ Practical | WebGPU |
| Transformer inference | ✅ Practical (medium models) | WebGPU |
| Tabular model training | ✅ Practical | Wasm + WebGPU |
| Small CNN/U-Net training | ⚠️ Sometimes practical | WebGPU |
| LoRA fine-tuning | ⚠️ Sometimes practical | WebGPU |
| Full large model training | ❌ Usually not | Graduated → cloud |
| Large diffusion training | ❌ Not practical | Graduated → cloud |

Heavy workloads use the Graduated Resources system (§6.10 of SPEC.md) to overflow to cloud GPUs when local hardware is insufficient.

---

## 10. Language Syntax: AI Programming (Semantic Graphs)

### DSPy-Style Signatures

The base unit is a **semantic contract** — named inputs and outputs with types.

#### Signature Formula Syntax

Separators:
- `->` public outputs
- `~>` hidden semantic outputs (implicit for some verbs)
- `=>` trace/debug outputs

```
# Minimal
question, context -> answer

# Typed
question:text, context:list[text] -> answer:text

# With hidden outputs (explicit, but usually implicit via verb choice)
question:text, context:list[text] -> answer:text ~> reasoning:text

# With traces
question:text -> answer:text ~> reasoning:text => trajectory:json, sources:list[text]
```

#### Named Signatures

```
sig AnswerQuestion =
  question:text, context:list[text] -> answer:text

sig AnswerScorer =
  question:text, answer:text -> score:float

sig ResearchAnswer =
  question:text, constraints:list[text] -> answer:text, confidence:float
```

### Semantic Verbs

| Verb | DSPy Equivalent | Implicit Hidden Outputs |
|---|---|---|
| `predict` | `dspy.Predict` | None |
| `think` | `dspy.ChainOfThought` | `reasoning:text` |
| `react` | `dspy.ReAct` | `reasoning:text`, `trajectory:json` |
| `judge` | Custom Judge | `reasoning:text` |
| `retrieve` | `dspy.Retrieve` | None |

#### Predict (No Reasoning)

```
answer = predict question, context -> answer:text
```

#### Think (Implicit Reasoning)

```
# Reasoning is implicit — no need to declare it
answer = think question, context -> answer:text

# Expose reasoning when needed
reasoning, answer =
  think question, context -> answer:text
    expose reasoning
```

#### React (Tool-Using Agent)

```
result =
  react question -> answer:text
    tools web_search, browse_page, calculator
    max_iters 6
    lm claude_3_5_sonnet

# With traces
trajectory, answer =
  react question -> answer:text
    expose trajectory
    tools web_search, browse_page
```

### Modules (Composable Graphs)

```
module AnswerThenScore =
  question:text, context:list[text] -> score:float:

  answer = think question, context -> answer:text
  score = predict question, answer.answer -> score:float

  return score
```

### Higher-Order Modules

```
module Refiner =
  question:text, context:list[text] -> final_answer:text:

  draft = predict question, context -> draft:text
  critique = think question, draft.draft -> critique:text
  final = predict question, context, draft.draft, critique.critique -> final_answer:text

  return final
```

Modules are callable from other modules:

```
module RetrievalRefiner =
  question:text -> answer:text:

  passages = retrieve question -> passages:list[text]
  answer = Refiner(question, passages)

  return answer
```

### Compilation / Optimization

```
compiled =
  compile AnswerThenScore
    optimizer mipro
    metric answer_quality
    teacher_lm gpt_4o

fit compiled on train_examples
eval compiled on dev_examples metric answer_quality
```

### Metrics

```
# Deterministic metric
metric answer_quality(example, pred):
  return exact_match(example.answer, pred.answer)

# LLM-as-judge metric
metric judged_quality(example, pred):
  return judge example.question, example.answer, pred.answer -> score:float
```

---

## 11. Language Syntax: Hybrid Compute Graphs

The real power: mixing data manipulation, ML, deterministic code, LLMs, and control flow in one program.

### Control Flow

#### If

```
result =
  if risk_score > 0.8 then
    predict question -> answer
  else
    draft
```

#### While (Refine Loop)

```
final =
  while state { draft = "", confidence = 0.0, iter = 0 }:
    cond state.confidence < 0.9 and state.iter < 3

    body:
      draft = think question -> answer
      score = judge question, draft.answer -> score:float
      return {
        draft = draft.answer,
        confidence = score.score,
        iter = state.iter + 1
      }
```

#### ForEach (Map)

```
chunk_summaries =
  foreach chunk in chunks parallel:
    predict chunk -> summary:text
```

### JS Functions as First-Class Nodes

```
# Call a JS function with typed signature
coverage = js score_coverage(notes:text, docs:list[text]) -> coverage:float
features = js build_features(slice:table, notes:text) -> tensor<float>[1, 16]
```

### Full Hybrid Example

```
# Inputs
user_query = input user_query:text
orders = scan "orders.parquet"
support_docs = scan "support_docs.parquet"

# 1) Data manipulation
customer_slice =
  from orders
    where customer_id == extract_customer_id(user_query)
    derive revenue = price * quantity
    group by customer_id
    summarize
      total_orders = count()
      total_revenue = sum(revenue)
      refund_rate = mean(refunded)

# 2) Semantic retrieval
docs = retrieve user_query from support_docs top_k 8

# 3) LLM map over chunks
doc_notes =
  foreach doc in docs parallel:
    predict doc -> note:text
      lm gpt_4o_mini

# 4) Deterministic JS function
notes = js merge_notes(doc_notes:list[text]) -> text

# 5) ML model inference (ONNX in browser)
risk_features = js build_risk_features(customer_slice, notes) -> tensor<float>[1, 16]
risk_score = onnx fraud_risk_v2(risk_features) -> float

# 6) Stats on the customer data
customer_fit =
  lm total_revenue ~ refund_rate data customer_slice

# 7) Conditional LLM pipeline
result =
  if risk_score > 0.8 then
    while state { draft = "", confidence = 0.0, iter = 0 }:
      cond state.confidence < 0.9 and state.iter < 3

      body:
        draft = think user_query, notes -> draft:text
        critique = predict user_query, state.draft, risk_score -> critique:text
          temperature 0.0
        revised, conf =
          think user_query, state.draft, critique -> revised:text, conf:float
            lm o1_mini
        return {
          draft = revised,
          confidence = conf,
          iter = state.iter + 1
        }
  else
    predict user_query, customer_slice, notes -> draft:text, confidence:float
      lm gpt_4o_mini

# 8) Plot the customer data
plot customer_slice
  aes x = total_orders y = total_revenue color = refund_rate
  geom point size = 3
  labs title = "Customer Profile"

# 9) Return
{ answer = result.draft, confidence = result.confidence, risk_score, customer_slice }
```

### Hybrid IR Type System

To support all node kinds, the type system spans:

```
# Scalars
text, bool, int, float, json, bytes, null

# Collections
list[text], list[float], list[table]

# Structured
struct { name:text, age:int }
enum ["low", "medium", "high"]
maybe[text]

# Data
table, record_batch, dataset
table<schema>

# Numeric
tensor<float>[batch, seq, d_model]
vector<float>[n]
matrix<float>[rows, cols]
embedding<1536>

# AI
model<lm>, model<classifier>, model<unet>
toolset[web_search, calculator]
state { draft:text, confidence:float, iter:int }
trace[json]
iterator[text]

# Signature
signature
```

### Effect Metadata

Each node carries effect information for optimization, caching, and safety:

```
type EffectInfo = {
  readsExternal: bool       // reads files, APIs
  writesExternal: bool      // writes files, APIs
  nondeterministic: bool    // LLM calls, random
  network: bool             // HTTP, WebRTC
  toolUse: bool             // agent tools
  mutableState: bool        // loop state
}
```

---

## 12. The JavaScript Surface

DataScript and JS are co-equal notebook citizens. JS users get a fluent builder API that compiles to the same IR.

### Data Manipulation

```javascript
const sales = ds.scan("sales_2026.parquet");

const dailyRevenue = sales
  .where(ds.and(
    ds.eq("status", "complete"),
    ds.in("region", ["NA", "EU"])
  ))
  .derive({
    day: ds.date("order_ts"),
    revenue: ds.mul("price", "quantity"),
    is_new: ds.lte("customer_age_days", 30),
  })
  .groupBy(["day", "channel"])
  .summarize({
    orders: ds.count(),
    units: ds.sum("quantity"),
    revenue: ds.sum("revenue"),
    pct_new: ds.mean("is_new"),
  })
  .arrange(["day", "asc"], ["revenue", "desc"]);
```

### Statistics

```javascript
const fit = ds.lm({
  data: housing,
  formula: ds.formula`log_price ~ sqft + bedrooms + age + neighborhood`,
  method: "qr",
});

const anovaTable = ds.anova(fit, { type: 2 });
const augmented = ds.augment(fit, { add: ["fitted", "resid", "std_resid"] });
```

Tagged templates carry formula syntax into JS:

```javascript
const f = ds.formula`y ~ x1 + x2 + C(group) + x1:x2`;
```

### Plotting

```javascript
const p = ds.plot(dailyRevenue)
  .aes({ x: "day", y: "revenue", color: "channel" })
  .line({ width: 2 })
  .point({ size: 2 })
  .scaleY(ds.currency("USD"))
  .labs({ title: "Daily revenue by channel", x: "Day", y: "Revenue" })
  .theme("minimal");
```

### AI Programming

Signatures use tagged templates to keep formula syntax:

```javascript
const AnswerQuestion = ds.sig`
  question:text, context:list[text] -> answer:text
`;

const answer = ds.think(AnswerQuestion)({ question, context });

// Inline signature
const score = ds.predict(ds.sig`
  question:text, answer:text -> score:float
`)({ question, answer: answer.answer });
```

Modules:

```javascript
const AnswerScorer = ds.module("AnswerScorer", m => {
  const question = m.input("question", "text");
  const context = m.input("context", ds.list("text"));

  const answer = ds.think(ds.sig`
    question:text, context:list[text] -> answer:text
  `).using({ question, context });

  const score = ds.predict(ds.sig`
    question:text, answer:text -> score:float
  `).using({ question, answer: answer.answer });

  m.output("score", score.score);
});
```

### Deep Learning

```javascript
const model = ds.model("sentiment_transformer", m => {
  const tokens = m.input("tokens", ds.tensor("int", ["batch", "seq"]));
  const mask = m.input("mask", ds.tensor("bool", ["batch", "seq"]));

  let x = ds.tokenEmbedding(tokens, { vocab: 50000, dim: 256 });
  x = ds.positionalEmbedding(x, { maxLen: 2048, mode: "learned" });

  x = ds.repeat(6, x =>
    ds.transformerEncoderBlock(x, { heads: 8, ff: 1024, dropout: 0.1, mask })
  );

  x = ds.layerNorm(x);
  x = ds.poolCLS(x);
  m.output("probs", ds.dense(x, { units: 2, activation: "softmax" }));
});
```

### Hybrid Control Flow

```javascript
const result = ds.if(
  ds.gt(riskScore, 0.8),
  () => ds.while(
    ds.state({ draft: "", confidence: 0.0, iter: 0 }),
    s => ds.and(ds.lt(s.confidence, 0.9), ds.lt(s.iter, 3)),
    s => {
      const draft = ds.think(ds.sig`question:text -> answer:text`)
        .using({ question });
      const score = ds.judge(ds.sig`question:text, answer:text -> score:float`)
        .using({ question, answer: draft.answer });
      return {
        draft: draft.answer,
        confidence: score.score,
        iter: ds.add(s.iter, 1),
      };
    }
  ),
  () => ds.value({ draft: directAnswer, confidence: 0.95 })
);
```

### JS Syntax Limits

Standard JS cannot provide:
- Operator overloading (`A * B` for matrix multiply) — TC39 proposal withdrawn
- Pipeline operator (`data |> filter |> group`) — still Stage 2
- Slice notation (`arr[1:3]`) — still Stage 1

DataScript exists precisely because these limits make JS awkward for data science. The JS builder API is good but never as concise as DataScript cells. Both compile to the same IR.

---

## 13. Notebook Architecture

### Multi-Language Cells

The notebook (mrmd-editor based) supports per-cell language selection:

| Cell Type | Purpose | Executes Via |
|---|---|---|
| **DataScript** | Data, stats, plots, models, AI | DataScript parser → IR → runtime |
| **JavaScript** | UI, control flow, custom logic, escape hatches | JS transforms → eval (or IR for ds.* calls) |
| **SQL** | Direct DuckDB queries | DuckDB-Wasm |
| **Markdown** | Documentation, narrative | Markdown renderer |

### Shared Namespace

Variables flow between cell types:

```
Cell 1 (DataScript):
  data = scan "sales.parquet"
  daily = from data group by day summarize revenue = sum(amount)

Cell 2 (JavaScript):
  // 'daily' is available as a table handle
  console.log(daily.schema);
  const filtered = daily.where(ds.gt("revenue", 10000));

Cell 3 (DataScript):
  plot daily
    aes x = day y = revenue
    geom line

Cell 4 (SQL):
  SELECT day, revenue FROM daily WHERE revenue > 10000

Cell 5 (Markdown):
  The daily revenue peaks on weekends, as shown above.
```

### Editor Features (per DataScript cell)

| Feature | Implementation |
|---|---|
| **Syntax highlighting** | Custom CodeMirror/Monaco language mode |
| **Autocomplete** | Column names from table schemas, function signatures, module names |
| **Hover** | Types, shapes, schema info from the IR |
| **Diagnostics** | Type errors, unknown columns, formula validation |
| **Go to definition** | Navigate to `sig`, `module`, `model` definitions |
| **Plot preview** | Inline rendered plots below the cell |

### Code Transforms (JS cells)

Based on the existing mrmd-js transform pipeline:

1. `const`/`let` → `var` for persistence across cells
2. Auto-insert `await` for async patterns
3. Normalize standalone object literals
4. Suppress assignment return values
5. Capture last expression as cell output

DataScript cells do NOT use these transforms — they have their own parser.

---

## 14. Implementation Strategy

### Implementation Language

**TypeScript** for the DataScript compiler, IR, runtime, and editor tooling.

| Concern | TypeScript Advantage |
|---|---|
| IR node types | Tagged unions with exhaustiveness checking |
| Signature/type system | Natural representation of field specs, types |
| Editor integration | Safe implementation of completions, hover, diagnostics |
| Refactoring | Language is evolving — TS catches breakage |
| Public API | JS users get ergonomic runtime, TS users get autocomplete |

JavaScript remains the runtime target and escape-hatch language for users.

### Package Layout

```
@datascript/parser         — Lexer, parser, AST for DataScript syntax
@datascript/ir             — Common Runtime IR types, builders, validators
@datascript/planner        — Logical → physical plan optimization
@datascript/runtime        — Plan execution (DuckDB, Polars, Rust kernels, WebGPU)
@datascript/js-api         — ds.scan(), ds.lm(), ds.plot(), ds.think() builder API
@datascript/stats          — Statistical kernels (QR, ANOVA, GLM)
@datascript/linalg         — Dense linear algebra (Rust/Wasm, optional BLAS)
@datascript/dl             — Deep learning layer definitions and training
@datascript/ai             — DSPy-style signatures, modules, optimization
@datascript/plot           — Grammar-of-graphics compiler and rendering
@datascript/editor         — CodeMirror/Monaco language mode
@datascript/notebook       — Cell execution, shared namespace, transforms
```

### Phased Roadmap (Data Science Layer)

#### Phase DS-1: Core Data + Stats
- DataScript parser for `scan`, `from`/`where`/`derive`/`group`/`summarize`
- Common Runtime IR (relational nodes only)
- DuckDB backend
- Formula parser (`y ~ x1 + x2`)
- `lm` with QR decomposition (Rust/Wasm kernel)
- `anova` (Type I, II)
- Basic `plot` (line, scatter, bar, histogram via Vega-Lite)
- JS builder API for all of the above
- **Milestone:** Scan parquet, run regression, see ANOVA table and diagnostic plots

#### Phase DS-2: ML + Feature Engineering
- Feature recipe syntax
- Train/test split
- sklearn-like `fit`/`predict`/`metrics`
- ONNX Runtime Web integration
- Cross-validation
- **Milestone:** End-to-end classification pipeline in the browser

#### Phase DS-3: Deep Learning
- `model` / `module` syntax for architecture definition
- Named tensor axes
- `compile` / `fit` / `predict` for training
- Keras/JAX WebGPU backend
- LoRA fine-tuning support
- Architecture presets (transformer, U-Net)
- **Milestone:** Train a small transformer classifier in the browser

#### Phase DS-4: AI Programming
- Signature formula syntax (`->` / `~>` / `=>`)
- `predict` / `think` / `react` / `judge` / `retrieve` verbs
- `module` definitions for composable graphs
- `compile` / `optimize` for DSPy-style prompt tuning
- Metrics definitions
- **Milestone:** Multi-step research agent with tool use

#### Phase DS-5: Hybrid Graphs + Control Flow
- `if` / `while` / `foreach` / `switch` / `retry` region nodes
- `js` function nodes with typed signatures
- ONNX/Keras call nodes
- Mixed data + ML + LLM pipelines
- Effect tracking and caching
- **Milestone:** The full hybrid example from §11

#### Phase DS-6: Specialized Domains
- Life sciences: FCS parsing, qPCR, dose-response, WSI
- Genomics: VCF, variant annotation
- Physics: simulation engine
- Time series: forecasting, decomposition
- NLP: tokenization, embeddings, classification
- **Milestone:** Lab instrument dashboard with custom analysis

### Estimated Scope (Data Science Layer Only)

| Component | Language | Est. LOC |
|---|---|---|
| DataScript parser (data/stats/plot/DL/AI syntax) | TypeScript | 4,000–6,000 |
| Common Runtime IR (types, builders, validators) | TypeScript | 2,000–3,000 |
| Planner (logical→physical, backend selection) | TypeScript | 2,000–3,000 |
| JS builder API (ds.scan, ds.lm, ds.plot, ds.think) | TypeScript | 3,000–4,000 |
| Stats kernels (QR, ANOVA, GLM, tests) | Rust → Wasm | 3,000–4,000 |
| Linear algebra kernels (matmul, solve, norms) | Rust → Wasm | 1,500–2,500 |
| Plot compiler (grammar→Vega-Lite/Canvas) | TypeScript | 2,000–3,000 |
| DL layer definitions | TypeScript | 2,000–3,000 |
| AI module system (signatures, compilation) | TypeScript | 2,000–3,000 |
| Editor language mode | TypeScript | 1,500–2,000 |
| **Total data science layer** | | **~23,000–33,500** |

Combined with core platform (~14,000–20,500 from SPEC.md), the full DataScript system is estimated at **~37,000–54,000 LOC**.

---

## Appendix: Syntax Reference Card

### Data Manipulation
```
data = scan "file.parquet"
result = from data where x > 0 derive y = x * 2 group by z summarize n = count()
train, test = split data test_size 0.2 stratify label seed 42
```

### Statistics
```
fit = lm y ~ x1 + x2 + C(group) data df method qr
anova_table = anova fit type 2
augmented = augment fit add fitted, resid
```

### Plotting
```
plot data
  aes x = col1 y = col2 color = group
  geom point alpha = 0.5
  geom line
  facet cols = group
  labs title = "Title"
  theme minimal
```

### Machine Learning
```
model = fit classifier algorithm gradient_boosting inputs x labels y
pred = predict model on x_test
report = metrics pred against y_test include auc, accuracy
```

### Deep Learning
```
model name:
  input x: tensor<float>[batch, features]
  output y: tensor<float>[batch, 1]
  h = dense x units 64 activation relu
  y = dense h units 1 activation sigmoid

compiled = compile name backend keras optimizer adam lr 1e-3 loss binary_crossentropy
history = fit compiled train data epochs 10
```

### AI Programming
```
sig Name = inputs -> outputs
answer = predict question, context -> answer:text
answer = think question, context -> answer:text
result = react question -> answer tools web_search max_iters 5

module Name = inputs -> outputs:
  step1 = think ...
  step2 = predict ...
  return step2

compiled = compile Name optimizer mipro metric quality teacher_lm gpt_4o
```

### Control Flow
```
result = if cond then expr1 else expr2

final = while state { x = 0 }:
  cond state.x < 10
  body:
    return { x = state.x + 1 }

items = foreach item in list parallel:
  predict item -> summary:text
```

### Signature Separators
```
->    public outputs
~>    hidden semantic outputs
=>    trace/debug outputs
```

---

*This specification describes the data science design intent for DataScript. It builds on the core platform spec (SPEC.md) and shares its infrastructure. Implementation details will evolve as the runtime IR and browser capabilities mature.*
