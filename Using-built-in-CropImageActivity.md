1. Include the library

 ```
 compile 'com.theartofdev.edmodo:android-image-cropper:2.1.+'
 ```

2. Add `CropImageActivity` into your AndroidManifest.xml
   
 ```xml
 <activity android:name="com.theartofdev.edmodo.cropper.CropImageActivity"/>
 ```

3. Start `CropImageActivity` using builder pattern from your activity

 ```java
 CropImage.activity(imageUri)
    .setGuidelines(CropImageView.Guidelines.ON)
    .start(this);
 ```

4. Override `onActivityResult` method in your activity to get crop result

 ```java
 @Override
 public void onActivityResult(int requestCode, int resultCode, Intent data) {
     if (requestCode == CropImage.CROP_IMAGE_ACTIVITY_REQUEST_CODE) {
         CropImage.ActivityResult result = CropImage.getActivityResult(data);
         if (resultCode == RESULT_OK) {
             Uri resultUri = result.getUri();
         } else if (resultCode == CropImage.CROP_IMAGE_ACTIVITY_RESULT_ERROR_CODE) {
             Exception error = result.getError();
         }
     }
 }
 ```