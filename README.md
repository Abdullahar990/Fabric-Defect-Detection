# Fabric defect detection

YOLOv8n fine-tuned for 100 epochs at 640 px to find holes, knots and stains in fabric.

**More:** https://m-abdullah-ab.vercel.app/notebooks

![Saved output of the notebook](output.png)

## Run it

Open `Fabrics_Defect_Detection.ipynb` in Google Colab with a GPU. `requirements.txt` lists the packages it imports.

- Dataset: a YOLO-format folder named `Fabric Defect Detection.v5-v1.yolov11`, with its `data.yaml`, inside `DRIVE_DIR` (top of the notebook, default `/content/drive/MyDrive`). The notebook moves it to `/content/`.
- Weights: `yolov8n.pt` is downloaded automatically. Training writes `/content/runs/detect/train/weights/best.pt`.
- Test image: put your own `df.jpeg` in `/content/`.

## Limits

- The dataset and trained weights are not in the repo.
- No metric was saved.
- The saved image comes from the old code, which drew only the last box and showed it with red and blue swapped. Both are fixed but not re-run.
- GitHub Actions only checks that the code cells are valid Python (`pytest`). It does not run them.
