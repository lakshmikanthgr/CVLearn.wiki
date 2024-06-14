## Edges
Edges represent the boundaries between different objects or region in an Image. Edges detected based on observing the changes in the color intensity and brightness within the Image.

* Edge is location of the image where color or intensity change.
* Detecting an edge means identifying a point where the gradient of the intensity function is high. Common edge detection algorithm are Canny, Sobel and Prewitt.
* Edges are represented as a set of connected pixels that have high intensity.
* This is used for object detection or segmentation and feature extraction.

## Contour
Contour are curves joining of all continuous points along the boundary that has same color or intensity. They often used to identify the boundary and the shape of the object within the image.
* Contours are continue curves that connect all the points along the boundary of an object.
* Detecting contour involves following the boundaries of an objects in the binary image. The image has to be thresholded to black and white.
* Contour are represented as list of points.
* It is used for object recognition, shape analysis and segmentation.

> Note: Edges are local properties of an image representing high intensity changes , while contours are global properties representing the boundaries of an Images.

## Masks
Masking is process of creating a binary image where pixels with in a specified range to set to one value(usually white or 255) and all other pixels are set to another value(usually black 0). This binary image(mask) can then used to isolate specific parts of the original image based on color.

## Morphological Operation
Morphological operation are set of Image processing techniques that process the images based on their shapes. These operations apply a structuring element to an input image, creating an output image of the same size. The most common morphological operations are 
> Erosion
> Dilation
> Opening
> Closing

### Erosion: 
1. Reduce the boundaries of foreground image.
2. Useful for removing small white noise, detach two connected objects..etc.
3. The Structuring element move across the image, and the pixel in the output image is 1 only if all the pixels under the structuring elements are 1 in the input image.
4. Function cv2.erode().

### Dilation:
1. Increase the object area.
2. Useful for joining broken parts of an object or making object more visible.
3. The structuring element moves across the image, and the pixel in the output image is 1 if at least one pixel in the structuring element is i in the input image.
4. Function cv2.dilate().

### Opening
1. An erosion followed by dilation.
2. Useful for removing small objects from an image while preserving the shape and size of large objects.
3. Function: cv2.morphologyEx() with cv2.MORPH_OPEN

### Closing
1. A dilation followed by Erosion.
2. Useful for closing the small holes inside a foreground objects.
3. Function: cv2.morphologyEx() with cv2.MORPH_CLOSE.

