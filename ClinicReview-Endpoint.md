# Add Rate to Clinic
***

### POST api/clinics/:clinicId/reviews
**BODY:**
```json
"request":"{
	"user":"string",
	"review":{
           "username":"string",
           "message":"string"
        },
	"createdUser": "string"
}"
```
***
### DELETE api/clinics/:clinicId/reviews/:reviewId
***

