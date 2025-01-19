# Welcome to the newsMagazine wiki!

## 1) How does this webpage work?
The front end site requests the database information through a custom NodeJs API and displays it.

The front can also pass data to the API for it to handle the updates, addings and deletes that will modify the database in a secure and controlled way.
 
Once this project is finished I will update the architecture diagrams. Currently this is how it's looking:

![General architecure, frontend connects with API which communicates with the database]()

![Database architecture.]()

## 2) Access and roles
Every **user** has unrestricted **_read_** permissions since no private information is displayed on the site.

Both **Writers and Artists** can access a privileged view to update their _**personal profiles**_. **Artists** are people who collaborate with writers to create images for their articles, their profiles include biography, social media and an illustration that showcases their talent.

As to **writers**, they also have access to a form in which they can _**create news**_ and format them with custom or preset styles.

<hr>

### Do you have any questions or suggestions for this wiki? Comment them below!