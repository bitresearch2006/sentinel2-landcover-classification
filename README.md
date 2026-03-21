## Sentinel-2 Landcover Classification (wip)

This repository contains code to train landcover classification models on Sentinel-2 data. The current pipeline allows for training a U-Net model with an EfficientNet backbone on Sentinel-2 L2A data from sentinelhub. Labels can be fetched from OpenStreetMap all over the world, or from the CNES Land Cover dataset for France. Finetuning Prithvi is WIP, as well as unsupervised pre-training for the U-Net and the Prithvi model.
The project was initially developed as part of a diploma-project at HTL-Spengergasse in cooperation with EOX IT Services and supported by the ESA Network of Resources Initiative. Team: Maximilian Wolf, Luis Kalckstein, Lilia Gerber, Dominik Fluch, Tobias Lendl

Setup
git clone git@github.com:MaxWolf-01/sentinel2-landcover-classification.git
cd sentinel2-landcover-classification
conda create -n s2lc python="3.10"
conda activate s2lc
pip install -r requirements.txt
Before you can run any scripts from the root dir, you will need to:

export PYTHONPATH="$PYTHONPATH:$(pwd)"
To download the training data, run src/data/download_sentinel.py and src/data/download_labels.py with the desired parameters. For more information, run the scripts with the --help flag or check the documentation in the source code. Configs for the data download, such as bands, resolution, timespan, evalscripts and pre-defined areas of interest can be found in src/configs/data_config.py.

Example:

python src/data/download_sentinel.py at --workers 2 --frequency QS  #  downloads a Sentinel-2 image for Austria every quarter per label
python src/data/download_labels.py at osm-multiclass --workers 4
Downloads can be interrupted and resumed by adding the --resume flag. For re-downloading, use the --overwrite flag.

Visualize the downloaded data with:

python src/data/plotting.py at osm-multiclass
Once you have the desired data, run the training script with the desired config, e.g.:

python src/train_segmentation.py at osm-multiclass efficientnet-unet-b5 --bs 32 --epochs 30 --loss-type focal --weighted-loss --name "wandb-run-name"  # disable wandb with "--wandb"
Flags like --type debug set presets for a batch size of 1, no logger, compiling, etc.

To use Prithvi, download the pretrained weights of the Prithvi foundation model from Hugging Face:

curl -L "https://huggingface.co/ibm-nasa-geospatial/Prithvi-100M/resolve/main/Prithvi_100M.pt?download=true" -o "weights/Prithvi_100M.pt"
Contributer Infos
Before commiting, make sure to

pip install pre-commit
pre-commit install
Or run pre-commit run --all-files to check manually.

To log runs to the wandb team workspace, add the name of the wandb entity in the .env file as WANDB_ENTITY.

Acknowledgements
The repository draws inspiration from the HLS Foundation repository and uses the IBM NASA Geospatial model (Prithvi).
The EfficientNet-Unet implementation is based on the EfficientNet-PyTorch repository.

                                                                                 -----------------------------------------------------

#Small Training

1. Download miniconda

wsl
cd ~
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh #Installation completed: ‘Miniconda3-latest-Linux-x86_64.sh’ saved [162067098/162067098]
bash Miniconda3-latest-Linux-x86_64.sh

2. Repo cloning 

git clone https://github.com/MaxWolf-01/sentinel2-landcover-classification.git
cd sentinel2-landcover-classification

3. Create env

conda create -n s2lc python=3.10
conda activate s2lc

4. Install req

pip install --upgrade pip
pip install -r requirements.txt
pip freeze > installed_requirements.txt

5. Set PYTHONPATH (IMPORTANT)
 
export PYTHONPATH="$PYTHONPATH:$(pwd)"
Make it permanent:
echo 'export PYTHONPATH="$PYTHONPATH:$(pwd)"' >> ~/.bashrc

# Important:  conda activate s2lc (Always activate in new terminal)

6. Setup Sentinel Hub Credentials

After getting client ID and secret

export SH_CLIENT_ID="7ee72987-ddf9-47b5-b224-5785476d6ac7"
export SH_CLIENT_SECRET="pbTDMfH8EUxO7m3o3MC2Z3bwlOtNHpP0"
echo 'export SH_CLIENT_ID="7ee72987-ddf9-47b5-b224-5785476d6ac7"' >> ~/.bashrc
echo 'export SH_CLIENT_SECRET="pbTDMfH8EUxO7m3o3MC2Z3bwlOtNHpP0"' >> ~/.bashrc
source ~/.bashrc
conda activate s2lc

7. Download Dataset

* Sentinel data: python src/data/download_sentinel.py small --workers 1 --frequency AS
# AttributeError: 'Namespace' object has no attribute 'labels'
* Labels: python src/data/download_labels.py small osm-multiclass --workers 1
# TypeError: features_from_bbox() got an unexpected keyword argument 'north'
# FileNotFoundError: [Errno 2] No such file or directory: '/home/bitdev/sentinel2-landcover-classification/logs/download.log'

Error fixing:

(a) Create logs folder
mkdir -p logs
(b) Fix OSMnx version
pip install osmnx==1.3.0
(c) Reactivate env
conda deactivate
conda activate s2lc

Run again: python src/data/download_labels.py small osm-multiclass --workers 1
# Error 1:
module 'osmnx' has no attribute 'features_from_bbox'

#Error 2:
osmnx._errors has no attribute 'InsufficientResponseError'

Fix:
(a) Remove current OSMnx
pip uninstall osmnx -y
(b) Install correct version
pip install osmnx==1.2.2

Open: nano src/data/download_labels.py
Replace: osm_data = ox.features_from_bbox( 
with: osm_data = ox.geometries_from_bbox(

Replace: except ox._errors.InsufficientResponseError:
with: except Exception:

Then run: python src/data/download_labels.py small osm-multiclass --workers 1

# 100% 6/6 Collected 5 label segments

8. Training script

python src/train_segmentation.py small osm-multiclass efficientnet-unet-b5 --bs 2 --epochs 5 --loss-type focal --weighted-loss --wandb --type debug

# Why didin't use the training script running command from README file?
# --bs 32 --epochs 30. On your system (8GB RAM, no GPU):
--bs 32 → will crash (out of memory)
--epochs 30 → very slow (hours/days)

Error1: TypeError: 'required' is an invalid argument for positionals
Fix: In nano file 
Replace: parser.add_argument("aoi", type=str, required=True, choices=list(AOIs))
With: parser.add_argument("aoi", type=str, choices=list(AOIs))
#Should remove in 3 lines

Error2: 1 label missing error
Fix: Re-download labels
python src/data/download_labels.py small osm-multiclass --workers 1 --overwrite

# Still collected 5 labels only

Fix: Remove 1 sentinel 0_5.tif
Inside sentinel folder: rm 0_5.tif

Error3: Need dataset normalization stats (mean & std)
Fix: Just change the command to
python src/train_segmentation.py small osm-multiclass efficientnet-unet-b5 --bs 2 --epochs 5 --loss-type focal --weighted-loss --wandb --type debug --recompute-mean-std (Only once with --recompute-mean-std) 

Error4: gamma = None
Fix: Add one parameter
python src/train_segmentation.py small osm-multiclass efficientnet-unet-b5 --bs 2 --epochs 5 --loss-type focal --focal-loss-gamma 2 --weighted-loss --wandb --type debug

# TRAINING COMPLETED!!!






