# Heterogeneous Soil Rebuilt Dataset

Labels were reconstructed from with-root gprMax H5 geometry files by locating root material ids greater than 50.

- `labels/heterogeneous_recovered_all_labels.csv`: all labels recovered from H5 geometry.
- `labels/heterogeneous_prediction_usable_labels.csv`: recovered labels whose 416x416 Final_image raw image exists. Includes geometry fields for audit only.
- `labels/heterogeneous_prediction_labels_safe.csv`: leakage-safe label table for external prediction testing.
- `external_test_raw_images/`: copied 416x416 with-root images usable for parameter prediction.
- `labels/heterogeneous_clutter_eval_pairs.csv`: raw-clean pairs for clutter-suppression evaluation.
- `clutter_clean_images/`: copied clean targets for available pairs.

Do not feed x/y center, bbox, area, radius, material, or soil parameters into prediction models. Use images as inputs and depth/radius as labels.
