## Android

### Screen Settings

Options such as locking screen orientation or setting it fullscreen are not currently supported directly from Qt code. Modify AndroidManifest.xml file in android folder of your app instead:

 * lock orientation: `android:screenOrientation="landscape"` in main `<activity>` tag
 * fullscreen: `android:theme="@android:style/Theme.NoTitleBar.Fullscreen"` in `<application>` tag