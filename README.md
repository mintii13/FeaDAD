## 🛠️ Getting Started

### Installation
- Clone this repo:

  ```shell
  git clone https://github.com/mintii13/FeaDAD.git && cd FeaDAD
  ```
- Prepare general experimental environment
  ```shell
  pip3 install torch==2.1.2 torchvision==0.16.2 torchaudio==2.1.2 --index-url https://download.pytorch.org/whl/cu118 && \
  pip3 install numpy==1.26.4 pandas openpyxl scikit-learn scikit-image numba timm==0.8.15dev0 imgaug faiss-gpu accimage perlin-numpy pyzorder geomloss transformers protobuf==3.20.1 tensorboard tensorboardX wandb fvcore==0.1.5.post20221221 fastprogress FrEIA adeval einops setproctitle Ninja && \
  pip3 install mmdet==2.25.3 mmselfsup
  ```
  
### Dataset Preparation
Please refer to [Datasets Description](data/README.md) for preparing visual AD datasets as needed.
- [x] [MVTecAD](data/README.md/###MVTecAD)
- [x] [VisA](data/README.md/###VisA)
### Train (Multi-class Unsupervised AD setting by default, MUAD)
- Check `data` and `model` settings for the config file `configs/METHOD/METHOD_CFG.py`
- Train with single GPU example: `CUDA_VISIBLE_DEVICES=0 python run.py -c configs/METHOD/METHOD_cfg.py -m train`
- Train with multiple GPUs (DDP) in one node: 
  - `export nproc_per_node=8`
  - `export nnodes=1`
  - `export node_rank=0`
  - `export master_addr=YOUR_MACHINE_ADDRESS`
  - `export master_port=12315`
  - `python -m torch.distributed.launch --nproc_per_node=$nproc_per_node --nnodes=$nnodes --node_rank=$node_rank --master_addr=$master_addr --master_port=$master_port --use_env run.py -c configs/METHOD/METHOD_CFG.py -m train`.
- Modify `trainer.resume_dir` to resume training. 
- Single-class Unsupervised AD (SUAD, not recommend currently)
  1. one `GPU-0` for training one `grid` class in `mvtec` dataset: `CUDA_VISIBLE_DEVICES=0 python3 run.py -c configs/vitad/single_cls/vitad_mvtec_bs16.py -m train data.cls_names=grid trainer.checkpoint=runs/vitad/single_class/vitad_mvtec_bs16/grid`
  2. one `GPU-0` for training all classes serially in `mvtec` dataset: `python3 runs_single_class.py -d mvtec -c configs/vitad/single_cls/vitad_mvtec_bs16.py -n 1 -m -1 -g 0`
  3. `$GPU_NUM` GPUs for training all classes parallelly in `mvtec` dataset:: `python3 runs_single_class.py -d mvtec -c configs/vitad/single_cls/vitad_mvtec_bs16.py -n $GPU_NUM -m 1`
  4. results will be saved in default dir: `runs/vitad/single_cls/vitad_mvtec_bs16`


### Test
- Modify `trainer.resume_dir` or `model.kwargs['checkpoint_path']`
- Test with single GPU example: `CUDA_VISIBLE_DEVICES=0 python run.py -c configs/METHOD/METHOD_cfg.py -m test`
- Test with multiple GPUs (DDP) in one node:  `python -m torch.distributed.launch --nproc_per_node=$nproc_per_node --nnodes=$nnodes --node_rank=$node_rank --master_addr=$master_addr --master_port=$master_port --use_env run.py -c configs/METHOD/METHOD_CFG.py -m test`.

### Visualization
- Modify `trainer.resume_dir` or `model.kwargs['checkpoint_path']`
- Visualize with single GPU example: `CUDA_VISIBLE_DEVICES=0 python run.py -c configs/METHOD/METHOD_cfg.py -m test vis=True vis_dir=VISUALIZATION_DIR`


### Model Checkpoints
The checkpoints according to detailed experimental results reported in the paper are available at:
**[Google Drive - Model Checkpoints](https://drive.google.com/drive/folders/1oL9gD7ba07gXlkVV3LAuLx7RiPH7wdU_?usp=sharing)**
