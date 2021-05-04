### 4.1 GAE/Other Issues:

In this project, we did not face any issues with the Google App Engine and Google Datastore.
Although we had other issues as follows,

In the Project proposal, it has been mentioned that we also share an image with hashtags on Instagram too but Instagram APIs are available only for Business accounts not for Personal Facebook profiles.

Facebook buttons like Share and Continue with Facebook buttons are not working at times.

Retrieving FB user images of a user is working in some systems only. For example, one of my teammates is able to see images in another system or not in their system for the application.

### 4.2 Google Appengine Datastore:

1) In this application we store the data in the image_ID, image_URL where the labels that have been generated have a score high than 75% to this Entity named **User_Images** in the Google Datastore.

2) In order to get the data from Google Datastore we will have to run a query that retrieves something specific from the User_Images where the image_ID is the same as the one that's given in the query after which the response is sent to the browser.

The query which is used is:

` Query query =`
                `new Query("User_Images").setFilter(new Query.FilterPredicate("image_id", Query.FilterOperator.EQUAL, imageId));`

3) The entity which we have used is **User_Images**.

![8](https://user-images.githubusercontent.com/65356966/116796654-f8bcc500-aa92-11eb-9d90-288673d94947.png)

4) The entity User_Images along with its properties/keys.

![9](https://user-images.githubusercontent.com/65356966/116796655-fc504c00-aa92-11eb-89fd-f67cac920de9.png)


### Google AppEngine Dashboard:

<img width="1440" alt="Screen Shot 2021-05-02 at 4 34 29 PM" src="https://user-images.githubusercontent.com/79540472/116831463-64229780-ab64-11eb-9c69-fb0166307206.png">

### Showing its usage:

![Screenshot (209)](https://user-images.githubusercontent.com/65356966/116947241-10ca4b00-ac31-11eb-8924-020fefb3adba.png)


