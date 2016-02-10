# API ROUTES

### Elastic Search 
| Method        | Endpoint           | Function  |
| ------------- |:-------------:| -----:|
| `GET`| /suggest/:input | elastic.getSuggestions |
| `POST` | /create |   elastic.addDocument  |


## Resource(Shows) / Episodes / Tags

| Method        | Endpoint           | Function  |
| ------------- |:-------------:| -----:|
| `POST` | /insert | resourceController.insertResource |
| `POST` | /getResource |   resourceController.getResource  | 
| `POST` | /likeResource |   userResourceController.likeResource  | 
| `POST` | /dislikeResource |   userResourceController.dislikeResource  | 
| `POST` | /resourceHistory |   userResourceController.markAsSeen  | 
| `POST` | /removeRelationship |   userResourceController.removeRelationship  | 
| `POST` | /insertEp |   resourceController.insertEpisode  | 
| `POST` | /editEp |   resourceController.editEpisode  |
| `GET` | /tags |   resourceController.getTags  |   


## User

| Method        | Endpoint           | Function  |
| ------------- |:-------------:| -----:|
| `GET` | /tags | resourceController.getTags |
| `GET` | /user/:user |   userController.getUser  | 
| `GET` | /userlike/:user |   userController.getLikes  | 
| `GET` | /userDislike/:user |   userController.getDislikes  | 
| `POST` | /getRec |   resourceController.getRec  | 

## Sign In

| Method        | Endpoint           | Function  |
| ------------- |:-------------:| -----:|
| `POST` | /signin | loginController.signin |
| `POST` | /signup |   loginController.signup  | 
| `POST` | /logout |   loginController.logout  | 