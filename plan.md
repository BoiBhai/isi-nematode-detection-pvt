# Approaches

1. Vanilla CNN on images
2. Convolution + Feature augmented NN
3. CNN -> 

## Reasons for including additional information with CV
1. Auxiliary confirmation/ deduction sometimes resolves visual ambiguities
2. Prunes improbable classes based on metadata


## Methods to augment CV with additional information
Data to incorporate:
1. structured metadata
2. tabular variables
3. text descriptions
4. spatiotemporal coordinates
5. sensor streams

# Pointers

2. Topological data analysis for partitionability analysis of datasets?
3. If variableSet-response relationship is noisy by structure, then
   1. Solution 1: try incorporating new variables
   2. Solution 2: try try creating new features
4. The CBM paper used NNs in both the concept identification layer as well as the prediction layer. If NN explainability is an issue, then taxonomists may as well as again:
   1. How are indecipherable image features being mapped to taxonomic features? Counter: decipheration has a limit; even the human mind deciphers through subconscious cues (someone's physique can be ideated based on how clothing drapes them).
   2. How are features interacting in indecipherable ways to provide a valid classification?


## Dataset specific tasks

### Data collection

#### Image requirements
1. New dataset of images of all 6 nematode species
2. Any additional tabular databases of the images' metadata (location, time, any expert annotated features, etc.) if collected
3. Scale bar removed images
4. 1-3 blank captures from microscope to identify specs and noise fields

#### Data and annotation requirements
1. Brightness, contrast, etc. settings on microscope at time of capture (helps preprocess images clearly)
2. Fully anotated specimen diagram-standard microsopic image of all kinds of nematodes


### Processing, layer 1
1. **Eliminate lens dirt and artifacts**
   1. Analyse static artifacts remaining constant over all images (black specs of dirt, grease, etc.).
   2. Elimination method should be additive so as to "undo" but not "washout" the artefact. Image reconstruction is important.
2. **Eliinate maginification labels**
   1. If possible obtain text-unappended-over-images dataset with fixed maginification

### ML, layer 2
1. For all captured images, train models that can identify:
   1. The anatomical position whose image it is. Separate anatomy-wise ML models may be used for subanatomy detection and prediction
   2. The subanatomical features present and their measurements and distances within the anatomical part

## Processing, layer 3
1. Create major axis (horizontal) along the vulval line exactly and the semi-minor axis (vertical) as the perpendicular from the anus upto the vulval line.
2. Call the length of the semi-minor axis the "radius", the location of the anus the "center"
3. Rotate images keeping major and minor axes horizontal and vertical respectively.
4. Crop a radial area of length 3*radius around the central anus. Center the image so that the anus remains at the center of the cropped image.
6. ENSURE THAT SCALE BAR IS NO LONGER PART OF THE IMAGE.

protopnet
we can create broden type dataset for nematodes and publish a paper