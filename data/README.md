# Datasets Descriptions for Anomaly Detection

---

### MVTecAD
- Download and extract [MVTecAD](https://www.mvtec.com/company/research/datasets/mvtec-ad) into `data/mvtec`.
- run`python data/gen_benchmark/mvtec.py` to obtain `data/mvtec/meta.json` that matches standard `DefaultAD` in `data/ad_dataset.py`.
```
data
├── mvtec
    ├── meta.json
    ├── bottle
        ├── train
            └── good
                ├── 000.png
        ├── test
            ├── good
                ├── 000.png
            ├── anomaly1
                ├── 000.png
        └── ground_truth
            ├── anomaly1
                ├── 000.png
```

### VisA
- Download and extract [VisA](https://amazon-visual-anomaly.s3.us-west-2.amazonaws.com/VisA_20220922.tar) into `data/visa`.
- Refer to [project page](https://github.com/amazon-science/spot-diff#data-preparation) for data preparation, and run.
- run`python data/gen_benchmark/visa.py` to obtain `data/visa/meta.json` that matches standard `DefaultAD` in `data/ad_dataset.py`.