# AI Image Colorization

An AI-powered image colorization application that converts
black-and-white photographs into colored images using
a pretrained deep learning model.

## Features

- Automatic black-and-white image colorization
- Pretrained deep learning model integration
- Image preprocessing using OpenCV
- LAB color space conversion
- Original and colorized image comparison
- Automatic saving of generated images

## Technologies Used

- Python
- OpenCV
- NumPy
- Deep Learning
- Convolutional Neural Networks
- Caffe Model

## Installation

git clone https://github.com/mayank-sketch/AI-Image-Colorization.git

cd AI-Image-Colorization

pip install -r requirements.txt

## Model Download

Download colorization_release_v2.caffemodel from
the original Caffe model repository:

https://github.com/richzhang/colorization/tree/caffe

Place the downloaded model in the project directory.

## Usage

python colorize.py --image input.jpg

The generated image will be saved as output.jpg.

## Results

| Original Image | Colorized Image |
| --- | --- |
| ![Original](input.jpg) | ![Colorized](output.jpg) |

## Future Improvements

- Graphical user interface
- Web-based image colorization
- Batch image processing
- Video colorization

## Acknowledgements

- Richard Zhang et al. - Colorful Image Colorization
- https://github.com/richzhang/colorization
- https://github.com/opencv/opencv
