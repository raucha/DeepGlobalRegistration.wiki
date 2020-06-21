Welcome to the DeepGlobalRegistration wiki!

# launch docker 
```
docker run --gpus all -it --net host -e DISPLAY=unix$DISPLAY --env="QT_X11_NO_MITSHM=1" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" --ipc=host -v $HOME/.Xauthority:/root/.Xauthority --user $(id -u):$(id -g) --cap-drop=ALL  --security-opt=no-new-privileges -e LOCAL_USER_ID=`id -u $USER` -e LOCAL_GROUP_ID=`id -g $USER` -e LOCAL_GROUP_NAME=`id -gn $USER` --shm-size=2gb --rm -v $HOME/Documents:/Documents --volume="/etc/group:/etc/group:ro" --volume="/etc/passwd:/etc/passwd:ro" --volume="/etc/shadow:/etc/shadow:ro" --volume="/etc/sudoers.d:/etc/sudoers.d:ro" my/deepo:latest bash
```

# launch test script
```
# test 3D match
python -m scripts.test_3dmatch --threed_match_dir ./threedmatch_test/ --weights ./outputs-copy/Experiment2/ThreeDMatchPairDataset03-v0.05/ResUNetBNF/SGD-lr1e-1-e100-b8i1-modelnout32/2020-06-15_12-55-00/checkpoint.pth

# train KITTI dataset
export BATCH_SIZE=4; export KITTI_PATH=/Documents; FCGF_WEIGHTS=./KITTI-v0.3-ResUNetBN2C-conv1-5-nout32.pth ./scripts/train_kitti.sh

# test KITTI dataset
python -m scripts.test_kitti --kitti_dir /Documents/ --weights ./outputs-copy/Experiment2/ThreeDMatchPairDataset03-v0.05/ResUNetBNF/SGD-lr1e-1-e100-b8i1-modelnout32/2020-06-15_12-55-00/checkpoint.pth
```

# launch tensorboard
```
tensorboard --logdir outputs
```