# To Do

### Create `note` model
    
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
  
  - [ ] index `note` to elasticseach store on `note` create in mongodb
  - [ ] update `note` in elasticsearch store on `note` update in mongodb
  - [ ] delete `note` from elasticsearch store on `note` delete in mongodb
  
### Implement REST API

  - [ ] GET /api/notes
  - [ ] POST /api/notes
  - [ ] UPDATE /api/notes/`{note_id}`
  - [ ] DELETE /api/notes/`{note_id}`
  - [ ] GET /api/notes/`{note_id}`
  - [ ] GET /api/notes/_search
    
### Frontend, AngularJS
