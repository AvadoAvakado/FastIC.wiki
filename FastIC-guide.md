Here is some examples of using FastIC's Comparator with different set ups:

# **1) Default contructor for comparing same pictures**
`new Comparator().compareImages(new File("firstImagePath"), new File("firstImagePath"));`

Returns:
`true`

Image:
![](https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorSameImages/firstImage.jpg)
Resized image 10x10 (zoomed):

<img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorSameImages/resizedfirstImage.jpg" width="128">

Simplified image 10x10 (zoomed):

<img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorSameImages/simplifiedfirstImage.jpg" width="128">

# **2) Default constructor for comparing different pictures**
`new Comparator().compareImages(new File("firstImagePath"), new File("secondImagePath"));`

Returns:
`false`

| First image | Second image |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorDifferentImages/firstImage.jpg" height="256"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorDifferentImages/secondImage.jpg" width="256"> |   

| First image resized 10x10(zoomed) | Second image resized 10x10(zoomed) |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorDifferentImages/resizedfirstImage.jpg" height="128"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorDifferentImages/resizedsecondImage.jpg" width="128"> |   

| First image simplified 10x10(zoomed) | Second image simplified 10x10(zoomed) |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorDifferentImages/simplifiedfirstImage.jpg" height="128"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorDifferentImages/simplifiedsecondImage.jpg" width="128"> |   

# **3) Default constructor for comparing image and it's extended copy**
`new Comparator().compareImages(new File("firstImagePath"), new File("firstExtendedImagePath"));`

Returns:
`false`

| First image(png 512x512) | Extended copy (png 512x650) |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorExtendedImage/firstImage.png" height="256"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorExtendedImage/firstImageExtended.png" width="256"> |   

| First image resized 10x10(zoomed) | Extended copy resized 10x10(zoomed) |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorExtendedImage/resizedFirstImage.png" height="128"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorExtendedImage/resizedFirstImageExtended.png" width="128"> |   

| First image simplified 10x10(zoomed) | Extended copy simplified 10x10(zoomed) |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorExtendedImage/simplifiedFirstImage.png" height="128"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorExtendedImage/simplifiedFirstImageExtended.png" width="128"> |                                          



