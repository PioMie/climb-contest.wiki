# Prerequisites
* [Google Cloud SDK ](https://cloud.google.com/sdk/install) and then Google App Engine cmd: `gcloud components install app-engine-java`
* [Maven](http://maven.apache.org/index.html)
* [STS](https://spring.io/tools/sts/all)

# Running the application
* Clone the repository: https://github.com/PioMie/climb-contest.git
* STS: File→Import→Existing Maven Projects and pick the folder from the cloned repository
* Set database credentials: perform [this steps](https://cloud.google.com/firestore/docs/quickstart-servers#set_up_authentication)
* `mvn appengine:run`
* Right click on project→Run as...→Spring Boot app
* open `http://localhost:8080/` on a browser

# Optional
* try [Google Cloud](https://cloud.google.com/)
* learn how to deploy an application there from [here](https://medium.com/google-cloud/getting-started-with-google-app-engine-and-spring-boot-in-5-steps-2d0f8165c89)