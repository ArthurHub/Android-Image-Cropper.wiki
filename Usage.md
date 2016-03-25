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