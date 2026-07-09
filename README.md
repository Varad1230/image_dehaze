# Single Image Dehaze

## Introduction
This program implements single image dehazing using the dark channel prior.

## Examples
<p align="center">
  <img src="./image/15.png" height="400" alt="Hazy input image" />
  <img src="./image/J.png" height="400" alt="Dehazed output image" />
</p>

## Requirements
- Python 3
- OpenCV
- NumPy

Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage
Place your images in the `image/` folder, then run:
```bash
python dehaze.py
```
Dehazed results are saved back into the `image/` folder with a `dehazed_` prefix, and previews are shown in OpenCV windows (press any key to advance to the next image).

## Algorithms
- Single Image Haze Removal Using Dark Channel Prior, Kaiming He, Jian Sun, and Xiaoou Tang, in CVPR 2009
- Guided Image Filtering, Kaiming He, Jian Sun, and Xiaoou Tang, in ECCV 2010

## License
This project is licensed under the terms of the [MIT License](./LICENSE).
