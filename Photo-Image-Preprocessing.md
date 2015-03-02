The purpose of the photo image preprocessor is to extract pixels which represent part of the extrusion profile.

Currently, our image processor is designed to be used with white extrusions only.

## Steps Used in Preprocessing

1. The image is cropped to a square by cutting equal amounts of each end of the long edges.
2. The image is scaled down to a standard size (e.g. 200x200 pixels).
3. The image is greyscaled using the minimum component of each channel. This favours white colours.
4. The image is brightness inverted. This improves the properties of the OpenCV adaptive threshold function.
5. The image is run through an adaptive threshold. This means that pixels are only selected if they are much brighter than their surrounding neighbours.
6. The image's contours are calculated.
7. The image's largest contour is selected.
8. The image's largest contour has it's area filled to form a mask.
9. The initial square, scaled image is masked using both the largest contour's area, and the entire set of contours to leave the extrusion profile's structure.

Implementation uses OpenCV for its basic image processing functions.
