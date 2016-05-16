![pick image](https://raw.githubusercontent.com/ArthurHub/Android-Image-Cropper/master/art/pick%20image.gif)

### Start pick image chooser
Create "chooser" intent using `Intent.createChooser` that will contains all the available Camera (`MediaStore.ACTION_IMAGE_CAPTURE`) and Gallery (`Intent.ACTION_GET_CONTENT`) activities on the device.  
Your can start the activity quickly by `CropImage.startPickImageActivity`, get the chooser intent using `CropImage.getPickImageChooserIntent` or create the intent yourself possible seperating camera and gallery intents.
```java
public void onSelectImageClick(View view) {
  CropImage.startPickImageActivity(this);
}
```

### Handle pick image activity result
The result of pick image activity is returned in `onActivityResult` method for the activity that started it.  
To retrieve the picked image uri use `CropImage.getPickImageResultUri` that will handle if the user used Camera or Gallery activity.  
Some Gallery activities may use external storage to pass the picked image that will require `Manifest.permission.READ_EXTERNAL_STORAGE` permissions that starting from Android Marshmallow (SDK version 23) you need to request at runtime. Because not all activities require external storage it is best to first check it using `CropImage.isReadExternalStoragePermissionsRequired`.
```java
@Override
@SuppressLint("NewApi")
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
  // handle result of pick image chooser
  if (requestCode == CropImage.PICK_IMAGE_CHOOSER_REQUEST_CODE && resultCode == Activity.RESULT_OK) {
    Uri imageUri = CropImage.getPickImageResultUri(this, data);

    // For API >= 23 we need to check specifically that we have permissions to read external storage.
    boolean requirePermissions = false;
    if (CropImage.isReadExternalStoragePermissionsRequired(this, imageUri)) {
      // request permissions and handle the result in onRequestPermissionsResult()
      requirePermissions = true;
      mCropImageUri = imageUri;
      requestPermissions(new String[]{Manifest.permission.READ_EXTERNAL_STORAGE}, 0);
    } else {
      // no permissions required or already grunted, can start crop image activity
      startCropImageActivity(imageUri);
    }
  }
}
```

### Handle permissions result *(API >= 23)*

```java
public void onRequestPermissionsResult(int requestCode, String permissions[], int[] grantResults) {
  if (mCropImageUri != null && grantResults.length > 0 && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
    // required permissions granted, start crop image activity
    startCropImageActivity(mCropImageUri);
  } else {
    Toast.makeText(this, "Cancelling, required permissions are not granted", Toast.LENGTH_LONG).show();
  }
}
```

### Start image crop activity

```java
private void startCropImageActivity(Uri imageUri) {
  CropImage.activity(imageUri)
    .start(this);
}
```