## Serialization
SimpleSave supports three different ways of serialization. First to a json file, to a xml file, or to a binary file. Json the default and normally the fastest and smallest way to serialize game data, but depending on your needs, you can change the method in the project settings under "SimpleSave".

## Encryption
SimpleSave supports the Advanced Encryption Standard(AES) with a 256bit key. By default this encryption is enabled, but you can disable is in the project settings under "SimpleSave", this is not recommended for the production build, just for debugging.

Some app stores require you to declare that you are using encryption. We are unable to provide legal advice, so for more information please see the appropriate page for the App Store you are using:

* [Google Play Store](https://support.google.com/googleplay/android-developer/answer/113770?hl=en-GB)
* [Apple App Store](https://developer.apple.com/documentation/security/complying_with_encryption_export_regulations)

(there may be other stores requiring encryption)

