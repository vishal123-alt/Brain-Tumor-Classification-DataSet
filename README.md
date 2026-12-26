# Brain Tumor Detection and Classification Using SVM

Classifies brain MRI images as glioma, meningioma, pituitary tumor or no tumor using HOG and texture features with an RBF SVM.

## Run
1. `pip install numpy matplotlib scikit-image scikit-learn notebook`
2. Put the images in `dataset/Training/<class>/` and `dataset/Testing/<class>/`.
3. Open `brain_tumor_svm.ipynb` and run all cells.

Academic prototype only, not for clinical use.

## Data
https://github.com/SartajBhuvaji/Brain-Tumor-Classification-DataSet
Copy its `Training` and `Testing` folders into `dataset/`.

## Results
Stratified 80/20 split after removing exact duplicates (574 test images): accuracy 0.9181, macro F1 0.9054. No patient IDs were used, so these are likely optimistic.

On the dataset's supplied split, after removing duplicates (101 test images, no `no_tumor`): accuracy 0.2871.
