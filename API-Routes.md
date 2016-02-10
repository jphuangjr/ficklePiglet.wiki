# API ROUTES

### Elastic Search 
| Method        | Endpoint           | Function  |
| ------------- |:-------------:| -----:|
| `GET`| /suggest/:input | elastic.getSuggestions |
| `POST` | /create |   elastic.addDocument  |


## Resource(Shows) / Episodes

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