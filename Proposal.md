## ** Facebook Image Caption Generator**

## **Project Description:**

Our application is mainly focused to generate a suitable caption of an image uploaded in the application. Here user can upload image which will be then stored on Google Datastore. Then we will analyze the image by using google cloud vision API which will then generate related tokens to describe the uploaded image by user. The application's flow is as follows: initially, the user can upload or grab a photo from Facebook; the photo uploaded will be displayed on the page, and then Google Computer Vision API will analyze the uploaded picture. 

Now, this analysis will display the objects present in the image. For example, if user uploads image of ‘Sunset’ then we are expecting to get general description of objects like sun, birds, mountains which will be there in an image. After getting these tokens from image, we will then insert that into a specified template to create a related caption for uploaded image. We will be creating these templates manually. Now as an output we will be displaying the caption for uploaded image from Facebook.

## **Flow diagram of our project -**

![image](https://user-images.githubusercontent.com/91152845/166420352-99c64836-cb0d-440f-b73c-8c816d797f41.png)

## **Mockup UI -**

![image](https://user-images.githubusercontent.com/91152845/166422457-80462e6b-c2ce-4972-a55d-374c81e3c3bb.png)

This is a mockup interface of our application. Application will simply detect objects from image like from above image People, Park, Trees etc are detected and we will insert these detected objects into manual template to generate suitable caption. We are hoping to get a desired output as above from our application.


**Table of Contents -**

[1. Intro](https://github.com/mnaik3/fbproject1_caption_generator/wiki/1.-Intro)

[2. Description](https://github.com/mnaik3/fbproject1_caption_generator/wiki/2.-Description)

[3. Demonstration of Application Working](https://github.com/mnaik3/fbproject1_caption_generator/wiki/3.-Demonstration-of-Application-working)

[4. GAE issues and GAE datastore](https://github.com/mnaik3/fbproject1_caption_generator/wiki/4.-GAE-issues-AND-GAE-Datastore)

[5. Java Code Documentation](https://github.com/mnaik3/fbproject1_caption_generator/wiki/5.-Java-Code-Documentatoin)

[6. Code](https://github.com/mnaik3/fbproject1_caption_generator/wiki/6.-Code)

[7. YouTube Video](https://github.com/mnaik3/fbproject1_caption_generator/wiki/7.-YouTube-Video)

[8. Analytics](https://github.com/mnaik3/fbproject1_caption_generator/wiki/8.-Analytics)

[Proposal](https://github.com/mnaik3/fbproject1_caption_generator/wiki/Proposal)
