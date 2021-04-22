### 1.1 Code repository:


### 1.2 Project proposal:
  

### 1.3 Github Commit History:


### 1.4 Description of Java/JSP files:

**Java class:**

`* CloudVision.Java `
- This java class is responsible for invoking the cloud vision API. Which also helps in generating the labels for the pictures selected from Facebook. It also stores and retrieves the image ID, image URL, and labels from the Datastore.

`* Upload.Java `
- Similarly to the CloudVision.java class, even here the stored and retrieved the image ID, image URL, and the labels from the Datastore. Along with invoking the Cloud Vision API and fetching the labels to or from the Datastore.

**JSP Files:**

`* Home.jsp`
- Firstly, all the UI design and styling is done in this JSP file. This interface gives the user the option of selecting the image either from the local machine or Facebook. If the user decides to select an image from Facebook then the picture is sent to the servlet for further processing and if the user selects to upload the photo from the local machine to the blobstore, then the Upload servlet is invoked for processing.
`* Lables.jsp`



`* Labels.jsp`