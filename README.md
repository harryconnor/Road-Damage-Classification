# Road-Damage-Classification

Classifying road damage as crack, pothole or surface erosion using classical computer vision and deep learning. Group coursework for COMP3204: Computer Vision.

## folders

- `edge/` edge and gradient features (sobel and canny) with an svm
- `bovw/` sift bag of visual words with an svm
- `CNN/` cnn trained from scratch, saved models for each fold are in `CNN/Models/`
- `road_damage_dataset_setup.ipynb` makes `folds.csv` and `ambiguous.csv` (already included)

all the notebooks have already been run so the results are already saved in them, no need to rerun just to see results

## setup

1. download the dataset from https://data.mendeley.com/datasets/697w4jkr2x/2 and put the Crack, Pothole and Surface Erosion folders in a folder called `Dataset/` in this main folder
2. `pip install -r requirements.txt`
3. open each notebook from inside its own folder and run from the top (they have already have results when you first download, from being run before)

## notebooks

- `edge/edge_basics.ipynb` run every cell then the run cells at the bottom
- `bovw/bovw_pipeline.ipynb` run every cell
- `CNN/CNN_Prototype.ipynb` trains or loads one fold, set `FOLD` and `TRAIN` at the top
- `CNN/CNN_Robustness_Test.ipynb` loads the 5 saved models and gives the 5 fold results
