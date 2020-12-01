Here is some examples of using FastIC's Comparator with different set ups:

<details><summary><h1>1) Default contructor for comparing same pictures</h1></summary>
<br>
`new Comparator().compareImages(new File("firstImagePath"), new File("firstImagePath"));`

Returns:
`true`

Image:
![](https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorSameImages/firstImage.png)
Resized image 10x10 (zoomed):

<img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorSameImages/resizedfirstImage.png" width="128">

Simplified image 10x10 (zoomed):

<img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorSameImages/simplifiedfirstImage.png" width="128">
</details>

<details><summary><h1>2) Default constructor for comparing different pictures**</h1></summary>
<br>
`new Comparator().compareImages(new File("firstImagePath"), new File("secondImagePath"));`

Returns:
`false`

| First image | Second image |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorDifferentImages/firstImage.png" height="256"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorDifferentImages/secondImage.png" width="256"> |   

| First image resized 10x10(zoomed) | Second image resized 10x10(zoomed) |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorDifferentImages/resizedfirstImage.png" height="128"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorDifferentImages/resizedsecondImage.png" width="128"> |   

| First image simplified 10x10(zoomed) | Second image simplified 10x10(zoomed) |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorDifferentImages/simplifiedfirstImage.png" height="128"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorDifferentImages/simplifiedsecondImage.png" width="128"> |   
</details>
<details><summary><h1>3) Default constructor for comparing image and it's extended copy**</h1></summary>
<br>
`new Comparator().compareImages(new File("firstImagePath"), new File("firstExtendedImagePath"));`

Returns:
`true`

| First image(png 512x512) | Extended copy (png 512x650) |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorExtendedImage/firstImage.png" height="256"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorExtendedImage/firstImageExtended.png" width="256"> |   

| First image resized 10x10(zoomed) | Extended copy resized 10x10(zoomed) |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorExtendedImage/resizedFirstImage.png" height="128"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorExtendedImage/resizedFirstImageExtended.png" width="128"> |   

| First image simplified 10x10(zoomed) | Extended copy simplified 10x10(zoomed) |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorExtendedImage/simplifiedFirstImage.png" height="128"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorExtendedImage/simplifiedFirstImageExtended.png" width="128"> |  
</details>
<details><summary><h1>4) Default constructor for comparing image and it's copy with line**</h1></summary>
<br>
`new Comparator().compareImages(new File("firstImagePath"), new File("firstImageWithLinePath"));`

Returns:
`false`

| First image | Copy with line |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorImageAndCopyWithLine/secondImage.png" height="256"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorImageAndCopyWithLine/secondImageWithLine.png" width="256"> |   

| First image resized 10x10(zoomed) | Copy with line resized 10x10(zoomed) |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorImageAndCopyWithLine/resizedsecondImage.png" height="128"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorImageAndCopyWithLine/resizedsecondImageWithLine.png" width="128"> |   

| First image simplified 10x10(zoomed) | Copy with line simplified 10x10(zoomed) |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorImageAndCopyWithLine/simplifiedsecondImage.png" height="128"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorImageAndCopyWithLine/simplifiedsecondImageWithLine.png" width="128"> | 
</details>
<details><summary><h1>5) Comparator with tuned 'PercentageOfAllowableDifference' value for comparing image and it's copy with line**</h1></summary>
<br>
`Comparator comp = new Comparator();`

`comp.setPercentageOfAllowableDifference(4);`

`comp.compareImages(new File("firstImagePath"), new File("firstImageWithLinePath"));`

Returns:
`true`

NOTE:

if you look at the simplified pictures, you can notice that only 4 pixels differ in the simplified pictures, which at a picture resolution of 10x10 is exactly 4 percent indicated during tuning

| First image | Copy with line |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorImageAndCopyWithLine/secondImage.png" height="256"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorImageAndCopyWithLine/secondImageWithLine.png" width="256"> |   

| First image resized 10x10(zoomed) | Copy with line resized 10x10(zoomed) |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorImageAndCopyWithLine/resizedsecondImage.png" height="128"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorImageAndCopyWithLine/resizedsecondImageWithLine.png" width="128"> |   

| First image simplified 10x10(zoomed) | Copy with line simplified 10x10(zoomed) |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorImageAndCopyWithLine/simplifiedsecondImage.png" height="128"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/defaultConstructorImageAndCopyWithLine/simplifiedsecondImageWithLine.png" width="128"> | 
</details>
<details><summary><h1>6) Fully tuned comparator for comparing image and it's copy with line**</h1></summary>
<br>
`Comparator comp = new Comparator(HashDetailing.HASH_DETAILING_6, 20, 4);`
`comp.compareImages(new File("firstImagePath"), new File("firstImageWithLinePath"));`

Returns:
`false`

| First image | Copy with line |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/fullyTunedComparatorImageAcndCopyWithLine/secondImage.png" height="256"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/fullyTunedComparatorImageAcndCopyWithLine/secondImageWithLine.png" width="256"> |   

| First image resized 20x20(zoomed) | Copy with line resized 20x20(zoomed) |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/fullyTunedComparatorImageAcndCopyWithLine/resizedsecondImage.png" height="128"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/fullyTunedComparatorImageAcndCopyWithLine/resizedsecondImageWithLine.png" width="128"> |   

| First image simplified 20x20(zoomed) | Copy with line simplified 20x20(zoomed) |
| --- | --- |
| <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/fullyTunedComparatorImageAcndCopyWithLine/simplifiedsecondImage.png" height="128"> | <img src="https://github.com/AvadoAvakado/WikiImages/blob/master/FastIC/fullyTunedComparatorImageAcndCopyWithLine/simplifiedsecondImageWithLine.png" width="128"> | 
</details>