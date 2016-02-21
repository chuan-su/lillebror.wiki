# To Do

### ~~Create note model~~
    
    {
        id: objectId
        body: String,
        vocabularies: [String],
        tags: [String],
        created_at: Date,
        updated_at: Date,
        reviewed_at: Date
    }
    
### Create / Update `note` in elasticsearch store
  
  - [x] index `note` to elasticseach store on `note` create in mongodb
  - [x] update `note` in elasticsearch store on `note` update in mongodb
  - [x] delete `note` from elasticsearch store on `note` delete in mongodb
  
### Implement REST API

  - [ ] GET /api/notes
  - [x] POST /api/notes
  - [x] UPDATE /api/notes/`{note_id}`
  - [x] DELETE /api/notes/`{note_id}`
  - [ ] GET /api/notes/`{note_id}`
  - [x] GET /api/notes/_search
    
### Frontend, AngularJS
