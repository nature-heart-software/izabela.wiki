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

![image](https://github.com/nature-heart-software/izabela/assets/15323067/061367f8-605b-4e1c-8a22-12ffdad22744)

* Select "Create a new IAM Role" (make sure you create a new one, you will run into issues if you select an existing one)
* Enter "izabela-tts" in "IAM role name"
* Click "Next" to confirm

![image](https://github.com/nature-heart-software/izabela/assets/15323067/5776954b-c79a-4008-8522-7ea313df6cc2)

* Enter "izabela-tts" in "Name"
* Click "Next" to confirm

![image](https://github.com/nature-heart-software/izabela/assets/15323067/878f00a1-64d1-4c78-b4bc-998352a07054)

* Click "Create identity pool"

![image](https://github.com/nature-heart-software/izabela/assets/15323067/c5d2f538-534c-462a-b2c1-dfea5d9b57f7)

You'll land on the Identity pools page. 
On that page you can copy the "Identity pool ID" for "izabela-tts". 
> **Note**: The region is before the ":" within the "Identity pool ID" ("ca-central-1" in this case)

![image](https://github.com/nature-heart-software/izabela/assets/15323067/ba76fc4f-d295-457f-8c26-efc563d4070f)
![image](https://user-images.githubusercontent.com/15323067/223084803-ac27f5b4-cb69-49b0-8498-3948e6c5b5c8.png)

# Enable access to Amazon Polly
Once your Cognito access has been created, enable access to Amazon Polly for your Identity Pool.
* Go to: [https://console.aws.amazon.com/iamv2/home?#/roles](https://console.aws.amazon.com/iamv2/home?#/roles) and click on "izabela-tts"

![image](https://github.com/nature-heart-software/izabela/assets/15323067/067e16b9-1a90-4306-8d50-ac8520f615aa)

You'll land on the detail page for the role "izabela-tts". On that page:
* Click on "Add permissions" then click on "Attach policies"

![image](https://github.com/nature-heart-software/izabela/assets/15323067/f827b59c-a3de-4726-ae5c-ee5b8b00f9c8)

You'll land on the policy list page for the role "izabela-tts". On that page:
* Search "Polly" to filter the list
* Check "AmazonPollyReadOnlyAccess"
* Click on "Attach permissions" to confirm

![image](https://github.com/nature-heart-software/izabela/assets/15323067/3f775a43-e481-4d64-98cc-bbc25ac4e7df)

After that you should be able to use Amazon Polly in Izabela.