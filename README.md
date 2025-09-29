# colab-upscale-pipeline
A Google Colab notebook for upscaling/inference with pretrained Super Resolution models. 
## How to use
1. In your google drive, create a folder named `Nnn` and a `input` and `output` folder inside `Nnn`.
2. Upload your images in the input
3. Access the [notebook](https://colab.research.google.com/drive/135ENsykTP4NPnTQsD7KgH2kFyhx0sNd-?usp=sharing) and make a copy.
4. Follow the steps in the notebook.
## How it works?
It get your images, preprocess them, turn into tensor and then do inference with the model of choice, and save it, simple as that, all thank to spandrel.
## Models
Any model architecture listed on [spandrel doc](https://chainner.app/spandrel/moduleIndex.html) should work, except for a combinination of big model (DRCT,...) and large image (around 1200 x 700), which would cause a memory overflow or something like that.

You can find some models at [OpenModelDB](https://openmodeldb.info/)
