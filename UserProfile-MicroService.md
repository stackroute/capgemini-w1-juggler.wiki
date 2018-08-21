# Main Objective
This microservice used to register the "Guest User" to a "Registered User". The login credentials are collected as required fields and other attributes can be added later in profile update.

# Model 

## Input
`"user": [{`

		`	"user_name": "",
			"email_id": "",
			"mobile_no": "",
			"password": "",
			"gender":"",
			"date_of_birth":"",
			"Languages_known": [{"","",""}],
			"genre": [{"","",""}],
			"location":"",
			"payment_methods":[{"",""}],		
			"likes":[{"",""}]
	}]`

### In the above model the mandatory fields are : `user_name`,`email_id`,`mobile_no`,`password`
`user_name` is unique

## Output(Database)
`"user": [{`

		`	"user_name": "", 
			"email_id": "",
			"mobile_no": "",
			"gender":"",
			"date_of_birth":"",
			"Languages_known": [{"","",""}],
			"genre": [{"","",""}],
			"location":"",
			"payment_methods":[{"",""}],		
			"likes":[{"",""}],
                    "Time_stamp":""

	}]`


The complete json is published in the message bus for further use by micro services
