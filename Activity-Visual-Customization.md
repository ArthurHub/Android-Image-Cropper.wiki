![activity visual customization](https://raw.githubusercontent.com/ArthurHub/Android-Image-Cropper/master/art/activity%20visual%20customization.png)

```xml
<resources>
  <style name="MyTheme" parent="@style/Theme.AppCompat">
    <item name="colorPrimary">#847</item>
    <item name="titleTextColor">@color/green</item>
    <item name="actionMenuTextColor">@color/green</item>
    <item name="android:textColorPrimary">@color/green</item>
  </style>
</resources>
```

```xml
<resources>
  <string name="crop_image_activity_title">Title</string>
  <string name="crop_image_menu_rotate_right">Rotate</string>
  <string name="crop_image_menu_crop">Crop</string>
</resources>
```

```java
CropImage.activity(imageUri)
  .setActivityMenuIconColor(Color.GREEN)
  .setAllowRotation(true)
  .setActivityTitle("Title")
  .start(this);
```

### Activity Title


### Rotation menu item


### Crop menu item