(Designing...)

Thoughts on binarising the image:
 * Downscaling the image can make edge detection more efficient, and remove noise from the image.
 * Canny edge detection could produce better results (untested)
 * At the expense of more processing, multiple methods could be used to vote on what pixels contain part of the extrusion.
 * Edge linking may be necessary if using edges to create islands.
 * Islands which escape a view-finder area are discarded.
 * Islands which are contained in other islands may be holes, but this may not be the case if the user is holding the extrusion with their hand.
