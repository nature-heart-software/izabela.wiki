> **IMPORTANT NOTE**: The credentials generated in this guide should be treated like passwords. **NEVER** share your credentials with anyone unless you know what you're doing. If you think your credentials are compromised, please return to the credentials page, generate new ones and delete the previous ones.

# Get Universal credentials instead
If you don't want to setup these credentials yourself, I provide a service that allows you to get access to most TTS engines.
[Learn more about it here.](https://github.com/nature-heart-software/izabela/wiki/How-to-get-Universal-credentials)

# Create a Google Cloud Platform account
* Go to: [https://cloud.google.com/gcp](https://cloud.google.com/gcp)
* Create a Google Cloud Platform account

![image](https://user-images.githubusercontent.com/15323067/137848375-bd6811dd-fa22-46a5-81d7-a6c744af37fd.png)

# Create a Google Cloud Platform project
Once your account has been created, create a new project if Google doesn't already ask you to.
* Go to: [https://console.cloud.google.com/projectcreate](https://console.cloud.google.com/projectcreate)
* Set "Izabela TTS" as project name and click create

![image](https://user-images.githubusercontent.com/15323067/139527826-61fd9f5e-5479-4249-8cd3-2c7728903eb9.png)

# Enable Google Cloud Speech-to-Text
Enable Google Cloud Speech-to-Text for the project if you want to use Speech-to-Text-to-Speech.
* Go to: [https://console.cloud.google.com/marketplace/product/google/speech.googleapis.com?project=izabela-tts](https://console.cloud.google.com/marketplace/product/google/texttospeech.googleapis.com?project=izabela-tts)
* Click on "Enable" and make sure "Izabela TTS" is selected at the top

![image](https://user-images.githubusercontent.com/15323067/223190983-aaeceefb-5a6f-4755-b705-2da1fa199c9f.png)

# Enable Google Cloud Translation
Enable Google Cloud Translation for the project if you want to use Translation.
* Go to: [https://console.cloud.google.com/marketplace/product/google/translate.googleapis.com?project=izabela-tts](https://console.cloud.google.com/marketplace/product/google/texttospeech.googleapis.com?project=izabela-tts)
* Click on "Enable" and make sure "Izabela TTS" is selected at the top

![image](https://user-images.githubusercontent.com/15323067/223190880-c47948a3-e19b-45be-b07a-acb1a1df5898.png)

# Create a Google Cloud service account credentials file
* Go to: https://console.cloud.google.com/apis/credentials?project=izabela-tts
* Click on "Create Credentials" and then "Service account" and make sure "Izabela TTS" is selected at the top

![image](https://user-images.githubusercontent.com/15323067/223192957-1ac0c0ee-4c7a-465b-a6ea-64589f3fb01a.png)

* Enter a name for the service account
* Click "Create and continue"

![image](https://user-images.githubusercontent.com/15323067/223193809-b340411d-0397-4c21-832f-d1fd43d7f773.png)

* Select the "Cloud Speech Client" role if you want to use Speech-to-Text-to-Speech
* Select the "Cloud Translation API User" role if you want to use Translation

![image](https://user-images.githubusercontent.com/15323067/223195034-a64fcdbf-40c4-4dc9-aca0-fd17727b9d3b.png)

* Press "Done" to create the service account
* You should be redirected to the credentials page then click on the newly created service account

![image](https://user-images.githubusercontent.com/15323067/223196240-806a3890-5c05-4018-ad1b-f022c2a84338.png)

* Go to "Keys"
* Click on "Add key" and "Create new key"

![image](https://user-images.githubusercontent.com/15323067/223196929-d008682c-1100-4740-93ae-8e31a48b590d.png)

* Select "JSON" and click on "Create"

![image](https://user-images.githubusercontent.com/15323067/223197156-ef3f2643-d5b3-4333-bd3c-853ccfcf0b3c.png)

You should be prompted to download the service account credentials file.
* Import the service account credentials file in Izabela

![image](https://user-images.githubusercontent.com/15323067/223198272-71d9b965-ba3f-47ad-aef8-16f92666f218.png)

You should see "Credentials found" and have access to Speech-to-Text-to-Speech and/or Translation from this point.

