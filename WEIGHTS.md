# Model Weights

Trained checkpoints are **not** stored in this Git repository because of their
size (~3 GB total). The table below lists every checkpoint produced by the
pipeline, the notebook that produces it, and the experiment it corresponds to.
Checkpoints are available from the author on request and will be deposited in a
permanent archive (e.g. Zenodo / Hugging Face) upon acceptance.

| Checkpoint | Produced by | Experiment |
|---|---|---|
| `best_PolypPVT.pth` (103 MB) | notebooks/13_nb12_sota_fair_protocol.ipynb | bapnet12new-ciktisi |
| `best_SegFormer_BCEDice.pth` (110 MB) | notebooks/13_nb12_sota_fair_protocol.ipynb | bapnet12new-ciktisi |
| `best_SegFormer_DG.pth` (110 MB) | notebooks/13_nb12_sota_fair_protocol.ipynb | bapnet12new-ciktisi |
| `best_A0_geometric_seed42.pth` (112 MB) | notebooks/14_nb16_augmentation_ablation.ipynb | nb16_augmentation_ablation |
| `best_A1_color_seed42.pth` (112 MB) | notebooks/14_nb16_augmentation_ablation.ipynb | nb16_augmentation_ablation |
| `best_A2_blur_noise_seed42.pth` (112 MB) | notebooks/14_nb16_augmentation_ablation.ipynb | nb16_augmentation_ablation |
| `best_A3_clahe_gamma_seed42.pth` (112 MB) | notebooks/14_nb16_augmentation_ablation.ipynb | nb16_augmentation_ablation |
| `best_A4_full_dg_seed42.pth` (112 MB) | notebooks/14_nb16_augmentation_ablation.ipynb | nb16_augmentation_ablation |
| `best_efficientnet_b4.pth` (78 MB) | notebooks/01_nb1_cnn_baselines.ipynb | bapnet1in-ciktisi |
| `best_resnet101.pth` (240 MB) | notebooks/01_nb1_cnn_baselines.ipynb | bapnet1in-ciktisi |
| `best_resnet50.pth` (164 MB) | notebooks/01_nb1_cnn_baselines.ipynb | bapnet1in-ciktisi |
| `best_E4_PVT_BCEDice.pth` (112 MB) | notebooks/02_nb2_pvt_transformer_E4-E7.ipynb | bapnet2-output |
| `best_E5_ResNet50_Bound.pth` (164 MB) | notebooks/02_nb2_pvt_transformer_E4-E7.ipynb | bapnet2-output |
| `best_E6_PVT_Bound.pth` (112 MB) | notebooks/02_nb2_pvt_transformer_E4-E7.ipynb | bapnet2-output |
| `best_E7_PVT_Bound_CBAM.pth` (112 MB) | notebooks/02_nb2_pvt_transformer_E4-E7.ipynb | bapnet2-output |
| `best_E7_seed123.pth` (112 MB) | notebooks/05_nb5_multiseed_E7.ipynb | bapnet5-output |
| `best_E7_seed7.pth` (112 MB) | notebooks/05_nb5_multiseed_E7.ipynb | bapnet5-output |
| `best_E8_seed123.pth` (112 MB) | notebooks/06_nb6_E8_bapnet_aux.ipynb | bapnet6-output |
| `best_E8_seed42.pth` (112 MB) | notebooks/06_nb6_E8_bapnet_aux.ipynb | bapnet6-output |
| `best_E8_seed7.pth` (112 MB) | notebooks/06_nb6_E8_bapnet_aux.ipynb | bapnet6-output |
| `best_E4_seed123.pth` (112 MB) | notebooks/07_nb7_E4_multiseed.ipynb | bapnet7-output |
| `best_E4_seed7.pth` (112 MB) | notebooks/07_nb7_E4_multiseed.ipynb | bapnet7-output |
| `best_E9_after_boundary_seed123.pth` (112 MB) | notebooks/10_nb9_E9_proposed_model.ipynb | bapnet9-output |
| `best_E9_after_boundary_seed42.pth` (112 MB) | notebooks/10_nb9_E9_proposed_model.ipynb | bapnet9-output |
| `best_E9_after_boundary_seed7.pth` (112 MB) | notebooks/10_nb9_E9_proposed_model.ipynb | bapnet9-output |
| `best_E9_seed123.pth` (112 MB) | notebooks/10_nb9_E9_proposed_model.ipynb | bapnet9-output |
| `best_E9_seed42.pth` (112 MB) | notebooks/10_nb9_E9_proposed_model.ipynb | bapnet9-output |
| `best_E9_seed7.pth` (112 MB) | notebooks/10_nb9_E9_proposed_model.ipynb | bapnet9-output || `swin_baseline_seed{42,7,123}.pth` (~110 MB each) | notebooks/20_nb17_swin_backbone.ipynb | Swin-Tiny baseline (warm-start source) |
| `swin_e9_seed{42,7,123}.pth` (~125 MB each) | notebooks/20_nb17_swin_backbone.ipynb | Swin-Tiny + full E9 protocol |
