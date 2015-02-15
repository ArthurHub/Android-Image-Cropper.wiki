# Android Image Cropper
public class `CropImageView` extends `FrameLayout`.

## Gradle
`compile 'com.theartofdev.edmodo:android-image-cropper:1.0.+'`

## Usage
Add `com.theartofdev.edmodo.cropper.CropImageView` in your layout XML.
```
<com.theartofdev.edmodo.cropper.CropImageView
    xmlns:custom="http://schemas.android.com/apk/res-auto"
    android:id="@+id/CropImageView"
    android:layout_width="match_parent"
    android:layout_height="0dp"
    android:layout_weight="1"
    custom:scaleType="fitCenter"
    custom:showGuidelines="onTouch"
    custom:fixAspectRatio="true"
    custom:cropShape="oval"/>
```

You can, alternatively, modify attributes programmatically by `CropImageView` methods:
```
CropImageView cropImageView = (CropImageView) findViewById(R.id.CropImageView);
cropImageView.setAspectRatio(5, 10);
cropImageView.setFixedAspectRatio(true);
cropImageView.setGuidelines(1);
cropImageView.setCropShape(CropImageView.CropShape.OVAL);
cropImageView.setScaleType(ImageView.ScaleType.FIT_CENTER);
```

#### Setting image to crop
To set image to crop using existing bitmap use `setImageBitmap(myBitmap)` or `setImageBitmap(myBitmap, exif)` to rotate the image correctly.
To set image to crop using Android URI (receiving from image picker) use `setImageUri(imageUri)`, it will automatically read image exif data to rotate it.
```
cropImageView.setImageBitmap(myBitmap, exif);
cropImageView.setImageUri(imageUri);
```

#### Retrieving cropped image
To retrieve the crop rectangle of the crop window use `getActualCropRect()` or to retrieve image contained within the crop window use `getCroppedImage()`.
If the image was loaded using URI you can specific required size so the cropped image will be sampled to match the size.
```
Rect rect = cropImageView.getActualCropRect();
Bitmap bitmap = cropImageView.getCroppedImage();
Bitmap bitmap = cropImageView.getCroppedImage(500,500);
```

#### Rotate
To rotate the image clockwise, call `rotateImage(int degrees)`, where degrees is a value between 0 and 360. The widget will automatically scale the image to fit current boundaries.
```
cropImageView.rotateImage(90);
```

#### Size
Note: `android:layout_width` and `android:layout_height` will set the FrameLayout of the crop widget, but not the image itself. However, the widget is built to automatically resize the given image within the FrameLayout according to `ImageView.ScaleType.CENTER_INSIDE` or `ImageView.ScaleType.FIT_CENTER`. If the original image dimensions are smaller than the FrameLayout both in width and height, it will center itself in the frame without any re-sizing or fit the available size preserving image ratio.

## Attributes and Methods
### custom:imageResource - setImageResource(int redId)
Sets the bitmap of the imageView by taking in an image ID or reference. If no ID is entered, Cropper will simply display nothing.

### custom:guidelines - setGuidelines(int guidelines)
Sets whether the guidelines within the crop window will be displayed. Setting the XML value "off" corresponds to an integer value of 0, indicating no guidelines will be displayed. Setting the XML value "onTouch" corresponds to an integer value of 1, indicating guidelines will be displayed when the cropWindow is touched. Setting the XML value "on" corresponds to an integer value of 2, indicating guidelines will always be displayed. Setting an integer value outside of 0-2 will cause a NullPointerException.

### custom:fixAspectRatio - setFixedAspectRatio(boolean fixAspectRatio)
Fixes the aspect ratio. If this is turned off, the crop window will reset and default to the size of the image, but with 10% padding on each side. If this is turned on, the crop window will reset and expand as much as possible given the aspect ratio.

### custom:aspectRatioX - setAspectRatio(int X, int Y)
Sets the X value of the aspect ratio, where the aspect ratio is equivalent to X / Y. Defaults to 1 / 1.

### custom:aspectRatioY - setAspectRatio(int X, int Y)
Sets the Y value of the aspect ratio, where the aspect ratio is equivalent to X / Y. Defaults to 1 / 1.

## License

Copyright 2013, Edmodo, Inc.

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this work except in compliance with the License. You may obtain a copy of the License in the LICENSE file, or at:

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.