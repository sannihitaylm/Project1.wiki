Issues faced in this project:


Google Datastore:

1) In this application we store the data in the image_ID, image_URL where the labels that have been generated have a score high than 75% to this Entity named **User_Images** in the Google Datastore.

2) In order to get the data from Google Datastore we will have to run a query that retrieves something specific from the User_Images where the image_ID is the same as the one that's given in the query after which the response is sent to the browser.

The query which is used is:

` Query query =`
                `new Query("User_Images").setFilter(new Query.FilterPredicate("image_id", Query.FilterOperator.EQUAL, imageId));`

3) The entity which we have used is **User_Images**.


4) The entity User_Images along with its properties/keys

5) The other entity called ' '

6) Another entity called ' ' 

Google AppEngine Dashboard:

(pic)

