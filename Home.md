Welcome to the Project1002 wiki!

## Introduction: 
In this project, we created an app called **"HashTag Generator"** that generates a Hashtag for the given picture. This can be achieved by either selecting the picture from a local machine or retrieve an image from the Facebook account of the user using "GraphAPI Tool" and the selected picture will send to Google cloud vision API, Based on the object, facial expressions, text detected in the image by API, it will generate labels. Using those labels this app suggests '#' tags for the images. Also, this app provides a feature to share the images along with provided Hashtags on Facebook

## Table of contents:
1. Description
2. Demonstration of Application working
3. GAE issues and GAE Datastore
4. JAVA code Documentation
5. Code
6. Youtube

## **1. Description:**

### 1.1 Path to Code repository:
[Github Code Repository:](https://github.com/Kavithad04/Project1002)

### 1.2 Path to Project Proposal:
[Project Proposal](https://github.com/rojabalakrishnan/SocialNetworkAppOnFacebook/wiki/Project-1-Proposal)

### 1.3 GitHub Commit History:

<img width="869" alt="Image (84)" src="https://user-images.githubusercontent.com/71798208/100925471-e49a7a80-3496-11eb-9e72-4d090e07797c.png">

<img width="926" alt="Image (83)" src="https://user-images.githubusercontent.com/71798208/100925476-e6643e00-3496-11eb-9f52-78877b4a4eaa.png">

### 1.4 Java Class:-

    1.4.1 CloudVision.Java - This class sends retrieved Facebook images to Cloud vision API and output will be saved on Google Datastore with 
    few conditions and the same will be retrieved and displayed on the resulting page.

    1.4.2 Upload.Java - This class sends images uploaded from desktop to Cloud vision API and output will save on Google Datastore and the 
    same will be retrieved and displayed on the resulting page.

### 1.5 JSP Files:-

    1.5.1 Home.jsp - Retrive an image from Facebook and upload 
    1.5.2 Labels.jsp - share an image to Facebook account

##  **2. Demonstration of Application working:**

### 2.1 Home Page of the Application:

<img width="763" alt="Image (70)" src="https://user-images.githubusercontent.com/71798208/100691952-ac802400-333e-11eb-85d3-899bd575faf7.png">

### 2.2 Choose an Image from Facebook:

### 2.3 Upload an Image from Desktop:

Here, Users can choose either from Desktop or from Facebook. In this example, I chose an image "Friends.jpg" from desktop


After choosing the image when the user clicks the "Generate" button, the image will be sent to Google cloud vision API to generate Labels along with scores. Whichever labels return a score of more than 75% will be sent to Google Datastore along with ImageID and ImageUrl.


## **3. GAE issues and GAE Datastore:**

In this project, we did not face any issue with the Google App Engine and Google Datastore but we faced issue on the below scnearios 

### 3.1 Issues faced in this project:

    3.1.1 Cannot share multiple hashtags on Facebook along with an image because of a new policy by Facebook, If the user wants an image to 
    include a hashtag, then the user has to type by themselves.

    3.1.2 Instagram - In the Project proposal it has been mentioned that we also share an image with hashtags on Instagram too but 
    Instagram APIs are available only for Business accounts not for  Personal Facebook profiles. 

### 3.2 Google DataStore:

    3.2.1 Storing the Data: In this Application we store image_ID, image_URL and resulting labels which has a score above 75% to the 
    Entity "User_images" in the datastore 
 
    3.2.2 Retriving the Data: To retrieve the stored data, we run a query that pulls the specifc row from the "User_images" whose 
    image_ID equals the one provided in the query and send the response back to the browser.

**And the Query we used is**   

Query q = new Query("User_Images.")
          .setFilter(new Query.FilterPredicate("image_id", Query.FilterOperator.EQUAL, imageId));

### 3.3 Datastore Dashboard:



### 3.4 Entity and the properties



### 3.3 Google App Engine:

**Dashboard:** 



## **4. JAVA code Documentation:**



## **5. Code:**

[Github Code repository path:](https://github.com/Kavithad04/Project1002)

## **6. Youtube:**

