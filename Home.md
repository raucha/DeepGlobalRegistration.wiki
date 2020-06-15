Welcome to the DeepGlobalRegistration wiki!

# launch docker 
```
$ Displaynumber=1
$ Xephyr :$Displaynumber -extension MIT-SHM -extension XTEST &
$ run --gpus all -it --net host -e DISPLAY=:$Displaynumber --env="QT_X11_NO_MITSHM=1" -v /tmp/.X11-unix/X$Displaynumber:/tmp/.X11-unix/X$Displaynumber:rw --ipc=host -v $HOME/.Xauthority:/root/.Xauthority --user $(id -u):$(id -g) --cap-drop=ALL  --security-opt=no-new-privileges -e LOCAL_USER_ID=`id -u $USER` -e LOCAL_GROUP_ID=`id -g $USER` -e LOCAL_GROUP_NAME=`id -gn $USER` --shm-size=2gb --rm -v $HOME/Documents:/Documents --volume="/etc/group:/etc/group:ro" --volume="/etc/passwd:/etc/passwd:ro" --volume="/etc/shadow:/etc/shadow:ro" --volume="/etc/sudoers.d:/etc/sudoers.d:ro" --security-opt=no-new-privileges my/deepo:ver3 bash
```

# launch test script
```
python -m scripts.test_3dmatch --threed_match_dir ./threedmatch_test/ --weights ./outputs-copy/Experiment2/ThreeDMatchPairDataset03-v0.05/ResUNetBNF/SGD-lr1e-1-e100-b8i1-modelnout32/2020-06-15_12-55-00/checkpoint.pth
```