> **IMPORTANT NOTE**: The credentials generated in this guide should be treated like passwords. **NEVER** share your credentials with anyone unless you know what you're doing. If you think your credentials are compromised, please return to the credentials page, generate new ones and delete the previous ones.

# Get Universal credentials instead
If you don't want to setup these credentials yourself, I provide a service that allows you to get access to most TTS engines.
[Learn more about it here.](https://github.com/nature-heart-software/izabela/wiki/How-to-get-Universal-credentials)

# Table of content
* [Create an Amazon Web Services account](#create-an-amazon-web-services-account)
* [Create a Cognito access](#create-a-cognito-access)
* [Enable access to Amazon Polly](#enable-access-to-amazon-polly)

# Create an Amazon Web Services account
* Go to: [https://aws.amazon.com](https://aws.amazon.com)
* Create an AWS account

![image](https://user-images.githubusercontent.com/15323067/142482900-cce31fcd-8ccc-4545-96a2-293ff208d366.png)

# Create a Cognito access
Once your account has been created, create a Cognito access to link to Izabela.
* Go to: [https://console.aws.amazon.com/cognito/v2/home](https://console.aws.amazon.com/cognito/v2/home) 
* Select the region closest to yours in the top right
* Click on "Create identity pool"

![image](https://user-images.githubusercontent.com/15323067/142485977-c2f87be6-9bd4-4332-93de-307b2e0fc1fa.png)

You'll land on the Identity pool creation page. On that page:
* Select "Guest Access"
* Click "Next" to confirm
* Select "Create a new IAM Role" (make sure you create a new one, you will run into issues if you select an existing one)

![image](https://github.com/nature-heart-software/izabela/assets/15323067/061367f8-605b-4e1c-8a22-12ffdad22744)

* Enter "izabela-tts" in "IAM role name"
* Click "Next" to confirm

![image](https://github.com/nature-heart-software/izabela/assets/15323067/5776954b-c79a-4008-8522-7ea313df6cc2)

* Enter "izabela-tts" in "Name"
* Click "Next" to confirm

![image](https://github.com/nature-heart-software/izabela/assets/15323067/878f00a1-64d1-4c78-b4bc-998352a07054)

* Click "Create identity pool"

![image](https://github.com/nature-heart-software/izabela/assets/15323067/c5d2f538-534c-462a-b2c1-dfea5d9b57f7)

You'll land on the role creation page for the Identity Pool we just created. On that page:
* Click on "Show details"
* Check that you're creating a new IAM Role called "Cognito_IzabelaTTSUnauth_Role"
* Click "Allow" to confirm

![image](https://user-images.githubusercontent.com/15323067/142490680-7c5c331a-bb7e-466d-a569-85d0c1573435.png)

You'll land on the detail page for the Identity Pool we just created. On that page:
* Select "JavaScript" in "Platform" to show the JavaScript code with our Cognito informations
* Copy the "region" value which should look like `eu-west-2` and paste it in the "Region" field in Izabela
* Copy the "IdentityPoolId" value which should look like `eu-west-2:xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` and paste it in the "Identity Pool ID" field in Izabela

![image](https://user-images.githubusercontent.com/15323067/142492229-a7cc1aef-ccf0-4237-80ad-5849fc6e4648.png)
![image](https://user-images.githubusercontent.com/15323067/223084803-ac27f5b4-cb69-49b0-8498-3948e6c5b5c8.png)

# Enable access to Amazon Polly
Once your Cognito access has been created, enable access to Amazon Polly for your Identity Pool.
* Go to: [https://console.aws.amazon.com/iamv2/home?#/roles](https://console.aws.amazon.com/iamv2/home?#/roles) and click on "Cognito_IzabelaTTSUnauth_Role"

![image](https://user-images.githubusercontent.com/15323067/142719893-94f24bce-f2b2-4032-b0f5-5e8f3c980d0a.png)

You'll land on the detail page for the role "Cognito_IzabelaTTSUnauth_Role". On that page:
* Click on "Attach policies"

![image](https://user-images.githubusercontent.com/15323067/142720004-dace8e66-5a73-4e40-9ef5-7ac7d082dcab.png)

You'll land on the policy list page for the role "Cognito_IzabelaTTSUnauth_Role". On that page:
* Search "Polly" to filter the list
* Check "AmazonPollyReadOnlyAccess"
* Click on "Attach policy" to confirm

![image](https://user-images.githubusercontent.com/15323067/142720035-6db46525-e828-470d-a9f5-3b31ae43afdf.png)

After that you should be able to use Amazon Polly in Izabela.