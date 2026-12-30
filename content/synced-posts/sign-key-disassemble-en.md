---
slug: sign-key-disassemble-en
title: APK Signing & Disassembly Tips
description: APK signing and disassembly tips for mock Android test data
date: '2026-04-15'
tags:
  - Android
  - SDET
published: true
lang: en
translationKey: sign-key-disassemble
---

## APK Signing

Sometimes you need to prepare APK test data, and you can use a small tool to handle it. The steps below are for macOS:

1. This tool requires a Java 8 environment to run, so you'll need to set that up first. Start by downloading [jre-8u351](https://www.oracle.com/tw/java/technologies/javase/javase8u211-later-archive-downloads.html) (pick the file that matches your OS).
2. After installing it, open vim to configure your environment. On macOS, the steps are:

    1. Run the command to enter edit mode:
       ```bash
       vim ~/.bash_profile
       # Press I to enter --INSERT-- mode
       ```
    2. Edit the contents:

       ```bash
       export JAVA_8_HOME=$(/usr/libexec/java_home -v1.8)
       alias java8='export JAVA_HOME=$JAVA_8_HOME'
       # default to java 8
       java8
       # When you're done editing, press ESC, then Shift+:, and type :wq (write & quit) to finish
       ```
    3. Reload the profile:
       ```bash
       source ~/.bash_profile
       ```
    4. Once the environment is set up, you're ready to use the [SignApk Tool (signapk.jar)](https://rickbsr.medium.com/%E7%B5%A6%E4%BA%88-android-apk-%E7%B3%BB%E7%B5%B1%E7%B0%BD%E5%90%8D-27b0e157d34d).

3. With the environment ready, here's the workflow for using the SignApk Tool:

- Basically, I first drop the APK file that needs to be re-signed into the tool folder (as shown below).

    ![Contents of the SignApk folder: signapk.jar, certificate.pem, key.pk8, README, and the APK to sign](/images/synced-blog/sign-key-disassemble-en/c62c3594275d8fdd7f67a19238b0ff824a06a7c805c557006f8dfa1f65f8135f.png)

- Open the README file in any IDE (VS Code, IntelliJ, Sublime, etc.).

    ![The signapk command in the README, with the purpose of each argument marked](/images/synced-blog/sign-key-disassemble-en/f5c85e09c1fa4d2666b61e820e6452c69dec50b2796b2c3c7b207bd046858bc8.png)

    In the image above, this means:
    - `source_app.apk` → the source APK dropped into the folder to be re-signed
    - `signed_app.apk` → the file name after signing
- Next, open a terminal, cd into the SignApk folder, and run the edited command from the README:
    ```bash
    $ java -jar signapk.jar certificate.pem key.pk8 source_app.apk  signed_app.apk
    ```
    
- Then you'll see the re-signed APK in the same folder.


## Assembling & Disassembling

Normally, the final step of building an APK packages the project files—including AndroidManifest.xml—into an APK file. This is called assembling. Conversely, the series of steps that unpacks an already-packaged APK back into its original project folder is called disassembling.

In this case, because I needed test data for a fairly extreme scenario and only cared about a few specific fields, it was faster to use a tool to edit the declarations directly and repackage it. In normal cases, though, an APK repackaged this way will definitely have problems running, so if you want to change a declaration, you should still go through the proper APK build process.

**Prerequisites**

First, install [apktool](https://ibotpeaches.github.io/Apktool/).

On macOS, you can install it directly with brew:

```bash
$ brew install apktool
```
![Output after brew install apktool finishes](/images/synced-blog/sign-key-disassemble-en/65dfd08977b97b715d0827918f299e945d727bd3bd3110c54e3cc893c01a5b8f.png)

If you see a screen like this, it has finished running.

After that, create a folder to hold the APK you plan to unpack. In the image below, I created apkPlayGround inside the Downloads folder.

![The apkPlayGround and SignApk folders in Downloads (some file names are masked)](/images/synced-blog/sign-key-disassemble-en/b0114a32899302ee6cd008c934d192f90a1838d5daed617d604740db99b1f64b.png)

Once that's done, open a terminal again and run these commands:

1. cd into the apkPlayGround folder:

    ```bash
    ~ cd Downloads
    ~ cd apkPlayGround
    ```
2. Run the apktool command to unpack the APK:
    ```bash
    ~ apktool d -f <the_apk_file_name>
    ```
3. After unpacking, you can open the APK—now back in repo form—in Android Studio.

    ![Project structure after apktool unpacks it: AndroidManifest.xml, smali, res, etc.](/images/synced-blog/sign-key-disassemble-en/4d5d7b078b094b5822b68207c7294d82cf42e12977cc8bfe34529333f72e16f7.png)

    Here, the main step is to open AndroidManifest.xml and change what you need to test into matching test data, e.g.:
    ```xml
   <uses-feature android:name="featureName" android:required="false" />
    <!-- etc... -->
    ```
4. After editing, run this command to pack the APK back up:
    ```bash
    ~ apktool b <the_apk_file_folder_path> -o <the_target_assembled_apk_file_name>
    ```

That's the whole workflow for quickly generating test data!

Note, however, that an APK generated in this unofficial way usually can't run, so it's only suitable when you just want to test whether specific fields can be read or parsed. When packaging an APK for real, you still need to go through the proper build process.
