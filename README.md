# Ad-to-Shelter Yield & Vet-Bill Engine (PetFinder.my - AI Fur Good)

**Live Interactive Demo:** https://github.io

## Overview
A zero-server-cost, 100% client-side AI architecture designed to maximize shelter sustainability and protect sponsor micro-grants for **PetFinder.my**. Using **ONNX Runtime Web (WebAssembly)**, two machine learning models run directly inside the user's browser at **$0.00 marginal operational cost**:

1. **Yield-Optimizer (`deficit_model.onnx` — 737.7 KB):** LightGBM classifier trained with strict `GroupKFold` by `RescuerID` (0.7509 OOF ROC-AUC, zero data leakage) to predict long shelter stay risk (`AdoptionSpeed == 4`, >100 days) and prioritize veterinary/food subsidies.
2. **Fraud-Shield (`fraud_model.onnx` — 1,043.4 KB):** Isolation Forest anomaly detector (100.0% synthetic fraud detection rate) that locks escrow payouts when intake patterns exhibit anomalous fees, cohort inflation, or missing documentation.

## License
- **Source Code:** MIT License
- **Documentation & Writeup:** CC BY 4.0
