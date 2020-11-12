# ExerciseSaas-LabelDetection

The application requires users to upload an image, after uploading the image is sent to _Google Cloud Vision API_ which detects and classify multiple objects within the image as labels.

## 1. Create Java Google App Engine Project in Intellij

1. If no project is currently open in IntelliJ IDEA, click Create New Project on the Welcome screen. Otherwise, select <b>File > New > Project.</b>
   As a result, the New Project wizard opens.
2. In the left-hand pane, select Java.
3. In the right-hand pane, select your project SDK.
4. Under Additional Libraries and Frameworks select Google App Engine.
   <br>
   ![image](https://user-images.githubusercontent.com/32559986/98888021-ea7ade00-244b-11eb-9717-2db7fbb5d4ea.png)
   <br>
5. Hit next and enter your project name and Click on Finish.

## 1. Checking Project Structure

1. From the File menu, select Project Structure.
2. Then click on Artifacts add the Web Application: Archive and Web Application: Exploded.
3. Hit Apply.

## 2. Running the Application

1. We will need to create the <i>input.jsp</i> and <i>output.jsp</i> and add the code to it from our repo.
2. Also need to create the servlets to handle the upload of images.
3. We will also need to update the web.xml to add our servlet and input.jsp
4. Next, in the toolbar, click on Run and then click on Run again in the dropdown menu. This will run your project in the local server.

### 2. Deploying Google App Engine Application

## 1. Create New Project and enable Google Vision

1. First we need to create a new project in the Google App Engine.
2. Then we have to enable the Cloud Vision API.
   <br>
   ![image](https://user-images.githubusercontent.com/32559986/98897833-29675e80-2461-11eb-83d6-e33fd0b7b0c7.png)
   </br>
3. Next, we our service account to access our project.
   <br>
   ![image](https://user-images.githubusercontent.com/32559986/98897891-3be19800-2461-11eb-81e4-4d4740966027.png)
   </br>
4. We have to authenticate with our service account by doing the following.
   <br>
   ![image](https://user-images.githubusercontent.com/32559986/98897922-4dc33b00-2461-11eb-8519-70d94a0f7fb7.png)
   </br>
5. We have to check to make sure that the status of the Service account is in active.
6. Now we create a private key to request the vision API from my application.
   <br>
   ![image](https://user-images.githubusercontent.com/32559986/98897959-67648280-2461-11eb-817e-7a4a51a73e48.png)
   </br>
7. This will download a json file that will allow access to the Google Vision API
   <br>
   ![image](https://user-images.githubusercontent.com/32559986/98897989-7a775280-2461-11eb-9883-b3931a7f8af1.png)
   </br>

## 2. Deploy the application using IntelliJ

1. To deploy our application, <b>Tools > Cloud Code > App Engine > Deploy to App Engine</b>
   <br>
   ![image](https://user-images.githubusercontent.com/32559986/98898225-f83b5e00-2461-11eb-9854-056d21f1c389.png)
   </br>
2. Then sign into your google acount and select the project that you created to deploy your project to.
3. Here is the link to our project deployed. https://20201111t042308-dot-abstract-plane-295309.wl.r.appspot.com/