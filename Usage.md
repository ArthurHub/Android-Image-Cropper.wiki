1. Include the library

 ```
 compile 'com.theartofdev.edmodo:android-image-cropper:1.2.+'
 ```

2. Add `CropImageView` into your activity

 ```xml
 <!-- Image Cropper fill the remaining available height -->
 <com.theartofdev.edmodo.cropper.CropImageView
    xmlns:custom="http://schemas.android.com/apk/res-auto"
    android:id="@+id/cropImageView"
    android:layout_width="match_parent"
    android:layout_height="0dp"
    android:layout_weight="1"
    custom:cropScaleType="fitCenter"/>
 ```

3. Set image to crop

 ```java
 cropImageView.setImageBitmap(bitmap);
 // or
 cropImageView.setImageUriAsync(uri);
 ```

4. Get cropped image

 ```java
 Bitmap cropped = cropImageView.getCroppedImage();
 // or (must subscribe to async event using cropImageView.setOnGetCroppedImageCompleteListener(listener))
 cropImageView.getCroppedImageAsync(CropImageView.CropShape.RECTANGLE, 400, 400);
 ```


You can, alternatively, modify attributes programmatically by `CropImageView` methods:
```java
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