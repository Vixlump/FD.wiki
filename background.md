Use: Background is a priority slot that can be used to play a single image, video or 360 degree element.

Code:
1. background:
2. enum(sta_img, 360_img, sta_vid, 360_vid)
3. int(x)
4. int(y)
5. int(x-scale)
6. int(y-scale)

Note:
360_img, 360_vid and sta_vid are not yet implemented.

Example:
* `background:`
* `sta_img`
* `0`
* `0`
* `1000`
* `1000`
* `background_name.JPG`

* `image:`
* `0`
* `0`
* `100`
* `100`
* `blue.png`