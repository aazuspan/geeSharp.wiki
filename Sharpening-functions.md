# Sharpening functions
Sharpening functions apply pan-sharpening algorithms to combine the spectral detail of one image (such as a multiband Landsat image) with the spatial detail of another image (such as a panchromatic Landsat band).

***
## PCA
### sharpening.PCA.sharpen(input, pan, _substitutePC_)
Principal component analysis (PCA) uses eigen-decomposition to convert correlated image bands into uncorrelated principal components (PCs). The high-resolution panchromatic band is swapped for one of the PCs (usually PC1), and the transformation is inverted to turn the components into a high-resolution, multiband image.  


#### Arguments
- input (ee.Image):  
  - An image to sharpen, usually multiband. The pan band should not be included in the input image.
- pan (ee.Image):
  - A single-band panchromatic image from which to extract spatial detail.
- _substitutePC (number, default: 1)_
  - The principal component which will be swapped with the pan band. Use 1 unless there is a good reason not to. 
#### Returns (ee.Image)
- A pan-sharpened image.

***
## Gram-Schmidt
### sharpening.GS.sharpen(input, pan)
Gram-Schmidt (GS) sharpening uses the Gram-Schmidt orthonormalization process to create linearly independent image bands. The high-resolution pan band is swapped for the first GS-transformed band, and the process is reversed to turn the components into a high-resolution multiband image.

#### Arguments
- input (ee.Image):  
  - An image to sharpen, usually multiband. The pan band should not be included in the input image.
- pan (ee.Image):
  - A single-band panchromatic image from which to extract spatial detail.
#### Returns (ee.Image)
- A pan-sharpened image.

***
## Brovey
### sharpening.brovey.sharpen(input, pan, _weights_)
Brovey sharpening calculates weighted intensity using the input bands, and transforms the input image based on the intensity and the panchromatic band to inject spatial detail, creating a high-resolution multiband image.

#### Arguments
- input (ee.Image):  
  - An image to sharpen, usually multiband. The pan band should not be included in the input image.
- pan (ee.Image):
  - A single-band panchromatic image from which to extract spatial detail.
- _weights (ee.List, default: Null)_
  - The relative weights to use for each band when calculating the image intensity. Weights should be provided as a list of numbers, where each number represents the weight for the corresponding band (for example, weights for a 3-band Landsat image could be `ee.List([0.5, 0.2, 0.3])`). Optimal weights depend on the sensor. If no weights are provided, equal weight will be given to each band. 
#### Returns (ee.Image)
- A pan-sharpened image.

***
## IHS
### sharpening.IHS.sharpen(input, pan)
Principal component analysis (PCA) uses eigen-decomposition to convert correlated image bands into uncorrelated principal components (PCs). The high-resolution panchromatic band is swapped for one of the PCs (usually PC1), and the transformation is inverted to turn the components into a high-resolution multiband image.  


#### Arguments
- input (ee.Image):  
  - An image to sharpen, usually multiband. The pan band should not be included in the input image.
- pan (ee.Image):
  - A single-band panchromatic image from which to extract spatial detail.
#### Returns (ee.Image)
- A pan-sharpened image.
***

## HPFA
### sharpening.HPFA.sharpen(input, pan, _kernelWidth_)
High-pass filter additive (HPFA) extracts spatial detail from a high-resolution pan-band and linearly adds it to the input bands, generating a high-resolution multiband image.

#### Arguments
- input (ee.Image):  
  - An 3-band image to sharpen. For accuracy, those bands must represent red, green, and blue. The pan band should not be included in the input image.
- pan (ee.Image):
  - A single-band panchromatic image from which to extract spatial detail.
- _kernelWidth (ee.Number, default: Null)_
  - The width of the square high-pass filter kernel used to extract detail from the pan-band. Leave blank unless there is a good reason not to. If no kernelWidth is provided, it will be calculated for optimal performance following Gangofner et. al. 2008.
#### Returns (ee.Image)
- A pan-sharpened image.

***

## Simple Mean
### sharpening.simpleMean.sharpen(input, pan)
Simple mean sharpening generates a high-resolution multiband image by calculating each band as the mean of the unsharpened band and the pan-band.

#### Arguments
- input (ee.Image):  
  - An image to sharpen, usually multiband. The pan band should not be included in the input image.
- pan (ee.Image):
  - A single-band panchromatic image from which to extract spatial detail.
#### Returns (ee.Image)
- A pan-sharpened image.