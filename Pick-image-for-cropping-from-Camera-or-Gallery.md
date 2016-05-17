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
Some Gallery activities may use external storage to pass the picked image so will require `READ_EXTERNAL_STORAGE` permissions to read it. For pre-Marshmallow (SDK 23) you need to request the permissions in the manifest:
```xml
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
```
Starting from Marshmallow you need to request it at runtime. Because not all activities require external storage it is best to first check it using `CropImage.isReadExternalStoragePermissionsRequired` so only to request it if-and-only-if it is required. Calling `requestPermissions` method will request the permission from the user asynchroniusly so startnig of the crop activity is posponed to `onRequestPermissionsResult`.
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

### Handle permissions result *(SDK >= 23)*
Result of permissions request is returned in `onRequestPermissionsResult` method, if the permissions were graned you can start the crop activity, otherwise you cannot read the picked image so you need to cancel it gracefully.  
The permission request was shown right after the user picked the image for cropping so it is obvious why the app required the permissions, no special dialog is required in that case, IMHO.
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
Finally you can start the crop activity, be it the built-in `CropImageActivity` or you custom activity using `CropImageView`.
```java
private void startCropImageActivity(Uri imageUri) {
  CropImage.activity(imageUri)
    .start(this);
}
```