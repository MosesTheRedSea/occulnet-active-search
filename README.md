# damp-active-search

[![Data Collection Pipeline](https://img.shields.io/badge/Project-Data_Collection_Nav-blue)](https://github.com/MosesTheRedSea/ros2-robot-audition-suite)
[![Sim2Real](https://img.shields.io/badge/Project-Sim2Real-purple)](https://github.com/MosesTheRedSea/occlunet-sim2real)
[![DAMP Core](https://img.shields.io/badge/Project-DAMP_Core-green)](https://github.com/MosesTheRedSea/damp-core)


> Developed at the Georgia Institute of Technology, Atlanta

DAMP-Active-Search (Disentangled Acoustic Multi-task Perception) is a robotics framework for active acoustic exploration and localization of occluded objects in indoor environments. It combines acoustic perception, belief map estimation, and information-driven navigation to enable a mobile robot to actively search for hidden targets using sound-based sensing.

> Docket Setup

Build the docker image

```bash
DOCKER_BUILDKIT=0 docker build -t foxy_acoustic -f docker/Dockerfile .
```


Run the container

```bash
docker run -it --net=host --name foxy_ros2 -v "$PWD/foxy_ws:/foxy_ws" foxy_acoustic
```

Start the container again

```bash
docker start -ai foxy_ros2
```

Build the workspace

```bash
source /opt/ros/foxy/setup.bash

