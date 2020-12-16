Image quality algorithms can be used to measure the distortion caused by image enhancement or compression techniques, including pan-sharpening. Different quality algorithms have been devised and can represent different types of distortion.

## Table of contents
* [Example](#Example)
* [Q](#Q)
* [ERGAS](#ERGAS)
* [RASE](#RASE)
* [PSNR](#PSNR)
* [MSE](#MSE)
* [RMSE](#RMSE)
* [Bias](#Bias)
* [DIV](#DIV)

***
## Example
Quality assessment functions all have the same required arguments and work in essentially the same way. This example demonstrates Q assessment, but can easily be adapted to a different algorithm.
```javascript
// Load the quality assessment functions
var quality = require('users/aazuspan/geeSharpening:quality')

// Calculate the mean universal image quality index (Q) between an original image and a pan-sharpened image.
var sharpenedQ = quality.Q.calculate(originalImg, sharpenedImg);
```

***

## Q
### quality.Q.calculate(referenceImage, assessmentImage, _perBand_, _geometry_, _scale_, _maxPixels_)
The universal image quality index, Q, measures distortion between a reference image and a modified version of that image as the product of changes in correlation, luminance, and contrast. Values range from -1 to 1, with 1 representing the lowest possible distortion (identical images). See Wang & Bovik, "A Universal Image Quality Index", 2002 for a detailed explanation.

#### Arguments
- referenceImage (ee.Image):  
  - An original image.
- assessmentImage (ee.Image):
  - A modified version of the original image.
- _perBand (boolean, default: false)_:
  - If true, a list of Q values will be returned for each band in the order of the image bands. If false, a single mean error value of all bands will be returned.
- _geometry (ee.Geometry, default: null)_
  - The region to calculate image statistics for. Quality will only be accurate within this region.
- _scale (number, default: null)_
  - The scale, in projection units, to calculate image statistics at.
- _maxPixels (number, default: 1000000000000)_
  - The maximum number of pixels to sample when calculating image statistics.

#### Returns (ee.Number or ee.List)
- The error value(s) for the two images, representing either the mean of all band error values or a list of individual band error values, depending on the perBand argument.

***

## ERGAS
### quality.ERGAS.calculate(referenceImage, assessmentImage, _perBand_, _geometry_, _scale_, _maxPixels_)
Dimensionless Global Relative Error of Synthesis (ERGAS) measures spectral distortion relative to the sharpening ratio. This compensates for the fact that larger increases in spatial resolution will typically result in greater spectral distortion. Values near to zero indicate low distortion. See Vaiopoulos 2011.

#### Arguments
- referenceImage (ee.Image):  
  - An original image.
- assessmentImage (ee.Image):
  - A modified version of the original image.
- _perBand (boolean, default: false)_:
  - If true, a list of Q values will be returned for each band in the order of the image bands. If false, a single mean error value of all bands will be returned.
- _geometry (ee.Geometry, default: null)_
  - The region to calculate image statistics for. Quality will only be accurate within this region.
- _scale (number, default: null)_
  - The scale, in projection units, to calculate image statistics at.
- _maxPixels (number, default: 1000000000000)_
  - The maximum number of pixels to sample when calculating image statistics.

#### Returns (ee.Number or ee.List)
- The error value(s) for the two images, representing either the mean of all band error values or a list of individual band error values, depending on the perBand argument.

***

## RASE
### quality.RASE.calculate(referenceImage, assessmentImage, _perBand_, _geometry_, _scale_, _maxPixels_)
Relative average spectral error (RASE) is a measure of spectral similarity. Values close to 0, relative to image intensity, represent minimal distortion. See Vaiopoulos 2011.

#### Arguments
- referenceImage (ee.Image):  
  - An original image.
- assessmentImage (ee.Image):
  - A modified version of the original image.
- _perBand (boolean, default: false)_:
  - If true, a list of Q values will be returned for each band in the order of the image bands. If false, a single mean error value of all bands will be returned.
- _geometry (ee.Geometry, default: null)_
  - The region to calculate image statistics for. Quality will only be accurate within this region.
- _scale (number, default: null)_
  - The scale, in projection units, to calculate image statistics at.
- _maxPixels (number, default: 1000000000000)_
  - The maximum number of pixels to sample when calculating image statistics.

#### Returns (ee.Number or ee.List)
- The error value(s) for the two images, representing either the mean of all band error values or a list of individual band error values, depending on the perBand argument.

***
## PSNR
### quality.PSNR.calculate(referenceImage, assessmentImage, _perBand_, _geometry_, _scale_, _maxPixels_)
Peak signal-to-noise ratio (PSNR) measures the distortion between a reference image and an assessment image. This algorithm implementation returns PSNR in decibels. Generally, high PSNR values represent less distortion between the reference image and the assessment image.

#### Arguments
- referenceImage (ee.Image):  
  - An original image.
- assessmentImage (ee.Image):
  - A modified version of the original image.
- _perBand (boolean, default: false)_:
  - If true, a list of Q values will be returned for each band in the order of the image bands. If false, a single mean error value of all bands will be returned.
- _geometry (ee.Geometry, default: null)_
  - The region to calculate image statistics for. Quality will only be accurate within this region.
- _scale (number, default: null)_
  - The scale, in projection units, to calculate image statistics at.
- _maxPixels (number, default: 1000000000000)_
  - The maximum number of pixels to sample when calculating image statistics.

#### Returns (ee.Number or ee.List)
- The error value(s) for the two images, representing either the mean of all band error values or a list of individual band error values, depending on the perBand argument.
***
## MSE
### quality.MSE.calculate(referenceImage, assessmentImage, _perBand_, _geometry_, _scale_, _maxPixels_)
Mean squared error (MSE) measures the difference between a reference image (such as an unsharpened multiband image) and an assessment image (such as a pan-sharpened multiband image). Generally, low MSE values represent less distortion between the reference and assessment image. Note that MSE values are relative to the intensity of the image, so it cannot be effectively used to compare between multiple images.

#### Arguments
- referenceImage (ee.Image):  
  - An original image.
- assessmentImage (ee.Image):
  - A modified version of the original image.
- _perBand (boolean, default: false)_:
  - If true, a list of Q values will be returned for each band in the order of the image bands. If false, a single mean error value of all bands will be returned.
- _geometry (ee.Geometry, default: null)_
  - The region to calculate image statistics for. Quality will only be accurate within this region.
- _scale (number, default: null)_
  - The scale, in projection units, to calculate image statistics at.
- _maxPixels (number, default: 1000000000000)_
  - The maximum number of pixels to sample when calculating image statistics.

#### Returns (ee.Number or ee.List)
- The error value(s) for the two images, representing either the mean of all band error values or a list of individual band error values, depending on the perBand argument.

***

## RMSE
### quality.RMSE.calculate(referenceImage, assessmentImage, _perBand_, _geometry_, _scale_, _maxPixels_)
Root mean squared error (RMSE) measures the root of the difference between a reference image (such as an unsharpened multiband image) and an assessment image (such as a pan-sharpened multiband image). Generally, low RMSE values represent less distortion between the reference and assessment image. Note that RMSE values are relative to the intensity of the image, so it cannot be effectively used to compare between multiple images.

#### Arguments
- referenceImage (ee.Image):  
  - An original image.
- assessmentImage (ee.Image):
  - A modified version of the original image.
- _perBand (boolean, default: false)_:
  - If true, a list of Q values will be returned for each band in the order of the image bands. If false, a single mean error value of all bands will be returned.
- _geometry (ee.Geometry, default: null)_
  - The region to calculate image statistics for. Quality will only be accurate within this region.
- _scale (number, default: null)_
  - The scale, in projection units, to calculate image statistics at.
- _maxPixels (number, default: 1000000000000)_
  - The maximum number of pixels to sample when calculating image statistics.

#### Returns (ee.Number or ee.List)
- The error value(s) for the two images, representing either the mean of all band error values or a list of individual band error values, depending on the perBand argument.

***

## Bias
### quality.bias.calculate(referenceImage, assessmentImage, _perBand_, _geometry_, _scale_, _maxPixels_)
Bias measures changes in mean intensity value due to image modification. Values close to 0 represent minimal distortion. See Vaiopoulos 2011.

#### Arguments
- referenceImage (ee.Image):  
  - An original image.
- assessmentImage (ee.Image):
  - A modified version of the original image.
- _perBand (boolean, default: false)_:
  - If true, a list of Q values will be returned for each band in the order of the image bands. If false, a single mean error value of all bands will be returned.
- _geometry (ee.Geometry, default: null)_
  - The region to calculate image statistics for. Quality will only be accurate within this region.
- _scale (number, default: null)_
  - The scale, in projection units, to calculate image statistics at.
- _maxPixels (number, default: 1000000000000)_
  - The maximum number of pixels to sample when calculating image statistics.

***

## DIV
### quality.bias.calculate(referenceImage, assessmentImage, _perBand_, _geometry_, _scale_, _maxPixels_)
Difference in Variance (DIV) measures changes in variance of intensity values due to image modification. Values close to 0 represent minimal distortion. See Vaiopoulos 2011.

#### Arguments
- referenceImage (ee.Image):  
  - An original image.
- assessmentImage (ee.Image):
  - A modified version of the original image.
- _perBand (boolean, default: false)_:
  - If true, a list of Q values will be returned for each band in the order of the image bands. If false, a single mean error value of all bands will be returned.
- _geometry (ee.Geometry, default: null)_
  - The region to calculate image statistics for. Quality will only be accurate within this region.
- _scale (number, default: null)_
  - The scale, in projection units, to calculate image statistics at.
- _maxPixels (number, default: 1000000000000)_
  - The maximum number of pixels to sample when calculating image statistics.


#### Returns (ee.Number or ee.List)
- The error value(s) for the two images, representing either the mean of all band error values or a list of individual band error values, depending on the perBand argument.