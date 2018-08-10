# Custom Splash Screen and Icon (created 7.27.18)

Make your desired pictures and make sure they have the right dimensions:

icon: 1024 x 1024

splash: 2732 x 2732

Name the files icon.png and splash.png and place them in the root of resources folder.

For some reason, `ionic cordova resources` was refusing to work. I used this [Ionic Resource Generator](https://github.com/harshzalavadiya/ionic-resource-generator). A copy of the executable is already included in the resources folder, so if you want to upload new images, skip to step 3.

How to use:
1. Download platform specific binary release from [here](https://github.com/harshzalavadiya/ionic-resource-generator/releases)

2. Copy executable to resources folder

3. Update your icon.png and splash.png in root of resources folder

4. open terminal in resource folder and run ionic-resource-generator generate 🎉