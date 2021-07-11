Videoanalytics is a library for exploring ways of extracting information from video.

- [Official documentation (readthedocs)](https://videoanalytics.readthedocs.io/en/l)

# Instructions for developers

## Running in conda environment with GPU

A GPU conda environment is provided for development.

Import conda environment (GPU):

~~~bash
conda env create -f videoanalytics-gpu.yml
~~~

Some examples are provided as jupyter notebooks.

~~~bash
conda activate videoanalytics-gpu.yml
jupyter notebook .
~~~

Posible workaround for error:

~~~
2021-07-04 10:13:53.920896: W tensorflow/stream_executor/platform/default/dso_loader.cc:59] Could not load dynamic library 'libcudart.so.10.1'; dlerror: libcudart.so.10.1: cannot open shared object file: No such file or directory; LD_LIBRARY_PATH: /home/nhorro/catkin_ws/devel/lib:/opt/ros/melodic/lib
2021-07-04 10:13:53.920969: I tensorflow/stream_executor/cuda/cudart_stub.cc:29] Ignore above cudart dlerror if you do not have a GPU set up on your machine.
~~~

~~~
cd /usr/local/cuda/lib64/
sudo ln -sf libcudart.so.10.2 libcudart.so.10.1
~~~

## Documentation

Generate HTML documentation.

~~~bash
make html
~~~

Generate PDF documentation.

~~~bash
make latexpdf
~~~

Update/generate UML diagrams (requires PlantUML)

~~~bash
make uml
~~~

Update github pages documentation.

~~~bash
make githubpages
~~~


## Training a custom object detector with DarkNet

FIXME

## Exporting YOLOv4 weights to Tensorflow

Follow instructions from [tensorflow-yolov4-tflite](https://github.com/hunglc007/tensorflow-yolov4-tflite).

## Training a custom feature extractor for DeepSORT

FIXME