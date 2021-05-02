* User can upload photos of their choice either from the local machine or from Facebook into Google Datastore
* Then the datastore verifies the uploaded picture is stored in it already or not. If it’s not present then it’ll send it to Google SaaS Computer Vision API.
* Google SaaS Computer Vision API processes that image which has been sent and generate labels
* The labels which are above 75% for the processed images will be stored as a field of Entity in the datastore. 
* The processed image is stored as blob(binary large object) image in entity along with data like image id,imageName and labels. We can retrieve it with the help of imageName from Datastore to application. 
* Result page displays the image with the suggested hashtags and user can also share the picture with hashtags on social media platform such as Facebook and Twitter.


