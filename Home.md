Welcome to the Project1002 wiki!

## Introduction: 
In this project, we created an app called **"HashTag Generator"** that generates a Hashtag for the given picture. This can be achieved by either selecting the picture from a local machine or retrieve an image from the Facebook account of the user using "GraphAPI Tool" and the selected picture will send to Google cloud vision API, Based on the object, facial expressions, text detected in the image by API, it will generate labels. Using those labels this app suggests '#tags' for the images. This app also provides a feature to share the images along with Hashtags on Facebook

## Table of contents:
1. Description
2. Demonstration of Application working
3. GAE issues and GAE Datastore
4. JAVA code Documentation
5. Code
6. Youtube

## **1. Description:**

1.1 Path to Code repository:
    [Github Code Repository:](https://github.com/Kavithad04/Project1002)

1.2 GitHub Commit History:

<img width="702" alt="Image (68)" src="https://user-images.githubusercontent.com/71798208/100691699-18ae5800-333e-11eb-8698-0470fb67162c.png">

<img width="803" alt="Image (65)" src="https://user-images.githubusercontent.com/71798208/100689505-72f8ea00-3339-11eb-9d63-e12dd159fe76.png">


1.3 Java Class:-

    1.3.1 CloudVision.Java - This class sends retrieved Facebook image to Cloud vision API and output will save on Google Datastore
    1.3.2 Upload.Java
    1.3.3 ObjectifyWebFilter.Java 
    1.3.4 ObjectifyWebListener.Java

1.4 JSP Files:-

    1.4.1 Home.jsp - Retrive an image from Facebook
    1.4.2 Labels.jsp - 

##  **2. Demonstration of Application working:**

### 2.1 Home Page of the Application:

<img width="763" alt="Image (70)" src="https://user-images.githubusercontent.com/71798208/100691952-ac802400-333e-11eb-85d3-899bd575faf7.png">

### 2.2 Upload an Image from Desktop:

Here, Users can choose either from Desktop or from Facebook. In this example, I chose from desktop

<img width="726" alt="Image (72)" src="https://user-images.githubusercontent.com/71798208/100691962-b0ac4180-333e-11eb-85a3-e48541614cd5.png">

### 2.3 Datastore has a "Friends.jpg" Image ID:

After choosing the image when the user clicks the "Generate" button, the image will be sent to Google cloud vision API to generate Labels along with scores. Whichever labels return a score of more than 75%, those labels will be sent to Google Datastore along with ImageID and ImageUrl.

<img width="900" alt="Image (78)" src="https://user-images.githubusercontent.com/71798208/100820837-fa129480-3403-11eb-9fca-22aa0f98b10d.png">

<img width="601" alt="Image (80)" src="https://user-images.githubusercontent.com/71798208/100821287-e74c8f80-3404-11eb-84ea-efa01c44316a.png">

### Choose an Image from Facebook:


## **3. GAE issues and GAE Datastore:**

## **4. JAVA code Documentation:**

## **5. Code:**

[Github Code repository path:](https://github.com/Kavithad04/Project1002)

## **6. Youtube:**

