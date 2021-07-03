Videoanalytics is a library for exploring ways of extracting information from video.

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


## Training a custom object detector with DarkNet

FIXME

## Exporting YOLOv4 weights to Tensorflow

FIXME

## Training a custom feature extractor for DeepSORT

FIXME