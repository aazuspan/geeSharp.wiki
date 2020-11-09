Image quality algorithms can be used to measure the distortion caused by image enhancement or compression techniques, including pan-sharpening. Different quality algorithms have been devised and can represent different types of distortion.

## Table of contents
* [Example](#Example)
* [Q](#Q)
* [PSNR](#PSNR)
* [MSE](#MSE)

***
## Example
Quality assessment functions all have the same required arguments and work in essentially the same way. This example demonstrates Q assessment, but can easily be adapted to a different algorithm.
```
// Load the quality assessment functions
var quality = require('users/aazuspan/geeSharpening:quality')

// Calculate the universal image quality index (Q) between an original image and a pan-sharpened image.
var sharpenedQ = quality.Q.calculate(originalImg, sharpenedImg);
```

***

## Q
### sharpening.Q.calculate(referenceImage, assessmentImage)
The universal image quality index, Q, measures distortion between a reference image and a modified version of that image as the product of changes in correlation, luminance, and contrast. Values range from -1 to 1, with 1 representing the lowest possible distortion (identical images). See Wang & Bovik, "A Universal Image Quality Index", 2002 for a detailed explanation.

#### Arguments
- referenceImage (ee.Image):  
  - An original image.
- assessmentImage (ee.Image):
  - A modified version of the original image.

#### Returns (ee.Number)
- The error value for the two images, representing the mean of all band error values.

***
## MSE
### quality.MSE.calculate(referenceImage, assessmentImage)
Mean squared error (MSE) measures the difference between a reference image (such as an unsharpened multiband image) and an assessment image (such as a pan-sharpened multiband image). Generally, low MSE values represent less distortion between the reference and assessment image. Note that MSE values are relative to the intensity of the image, so it cannot be effectively used to compare between multiple images.

#### Arguments
- referenceImage (ee.Image):  
  - An original image.
- assessmentImage (ee.Image):
  - A modified version of the original image.

#### Returns (ee.Number)
- The error value for the two images, representing the mean of all band error values.

***
## PSNR
### sharpening.PSNR.calculate(referenceImage, assessmentImage)
Peak signal-to-noise ratio (PSNR) measures the distortion between a reference image and an assessment image. This algorithm implementation returns PSNR in decibels. Generally, high PSNR values represent less distortion between the reference image and the assessment image.

#### Arguments
- referenceImage (ee.Image):  
  - An original image.
- assessmentImage (ee.Image):
  - A modified version of the original image.

#### Returns (ee.Number)
- The error value for the two images, representing the mean of all band error values.