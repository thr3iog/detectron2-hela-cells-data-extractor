# Intro
Detectron2 Mask-RCNN-50 based HeLa cell detection and data extraction code.

Trained model is inside `cells_learner/models`. Trained model info:
```
class_names = ['Alive cells']
cfg_num_workers = 1
cfg_ims_per_batch = 1
cfg_base_lr = 0.00025
cfg_max_iter = 3500
cfg_solver_steps = []
cfg_batch_size_per_image = 256
cfg_num_classes = 1
```

Model was trained on alive cells, dead cells were not marked in training data. \
For marking the cells in COCO format https://www.makesense.ai/ tool was used

## Train
To launch training:
1. Use `cells_learner.ipynb`
2. In the first field of the script, location of labels and data is defined

Trained model is saved in `cells_learner/models`

## Cell fluorescence research
Calculations were done using scripts in `cells_brightness_intime`

To do calculations:
1. Copy over trained model to folder, so it's like `cells_brightness_intime/models`
2. Add data folder at root of folder like `cells_brightness_intime/my_hela_cell_pngs`
3. Use `cells_detect.ipynb` script and in first field define folders to segment cells for
4. Now provide output COCO `marked.json` segmentations to expert to increase accuracy (strive for 100% accuracy in research). May use `export_for_cocoing.ipynb` helper.
5. Import expert modified segmentations near same `marked.json` files, but now as `marked1.json`
6. Launch `cells_data_extract.ipynb` to begin data extraction from segmentations
7. Final data is in `results/<cell_png_name_folder>/test_results/extracted_cells_data/cells_brightness_data.csv`

Extra: \
May use `coco_acc_tester.ipynb` to check accuracy between `marked.json` and `marked1.json` (from model output and after expert corrections accuracy metrics evaluation)

## Cell electrophysiology research
Calculations were done using scripts in `cell_electric`

To do calculations:
1. Copy over trained model to folder, so it's like `cell_electric/models`
2. Add data folder at root of folder like `cell_electric/my_hela_cell_pngs`
3. Use `cells_detect.ipynb` script and in first field define folders to segment cells for
4. Now provide output COCO `marked.json` segmentations to expert to increase accuracy (strive for 100% accuracy in research). May use `export_for_cocoing.ipynb` helper.
5. Import expert modified segmentations near same `marked.json` files, but now as `marked1.json`
6. Launch `cells_data_extract.ipynb` to begin data extraction from segmentations
7. May use `transfection_mark.ipynb` to mark transfected cells in photos and in results CSV
8. Final data is in `results/<cell_png_name_folder>/test_results/extracted_cells_data/cells_brightness_data.csv`
9. Now need to merge data in model output with data from electrophysioligy recordings and map the measured cell, where needle was inserted with segmentation ID in CSV. That was done using `electric_merge_all_segmentations.ipynb` and `electric_merge.ipynb`. Final data to process further will be in file output names you define in scripts, to link segmentations data with cells that were measured.

Extra: \
May use `coco_acc_tester.ipynb` to check accuracy between `marked.json` and `marked1.json` (from model output and after expert corrections accuracy metrics evaluation)

## Acknowledge
- For Detectron2 training started and reworked from this example tutorial code: [here](https://github.com/bnsreenu/python_for_microscopists/blob/master/330_Detectron2_Instance_3D_EM_Platelet.ipynb)