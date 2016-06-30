* Use nouns for resource names; the HTTP method represents the verb or action, and the resource represents the target of that action

* Name non-collection resources using the singular form:

        GET /ac/status
		{
		  "on": true,
		  "temperature": 70,
		  "fanSpeed": 2
		}

        PUT /ac/status?on=false

        PUT /ac/status?temperature=72
        
        PUT /ac/status?fanSpeed=3
               
* If a GET on a collection resource will return a complete representation of the collection's elements, name the collection using the plural form:

		POST /notes
		message=1st%20Note
		
		POST /notes
		message=2nd%20Note

		GET /notes
		[
			{
				"noteID": 101,
				"message": "1st Note"
			},
			{
				"noteID": 102,
				"message": "2nd Note"
			}
		]

* If a GET on a collection resource should not return complete elements (for example, if the data structures representing the elements themselves are large):
	* Name the collection using the singular form:

			POST /contact
			firstName=John&lastName=Doe&address=123%20Main%20St.&city=Boston&state=MA&zipCode=01234
	
			POST /contact
			firstName=Jane&lastName=Smith&address=456%20Main%20St.&city=Boston&state=MA&zipCode=01567

	* Create one or more sub-resources that provide a partial view of the elements' contents, also using the singular form:

			GET /contact/list
			[
				{
					"contactID": 101,
					"firstName": "John",
					"lastName": "Doe"
				},
				{
					"contactID": 102,
					"firstName": "Jane",
					"lastName": "Smith"
				}
			]

	* Create one or more sub-resources that return individual collection elements using either the singular or plural form as appropriate:

			GET /contact/details?contactID=101
			{
				"contactID": 101,
				"firstName": "John",
				"lastName": "Doe",
				"address": "123 Main St.",
				"city": "Boston",
				"state": "MA",
				"zipCode": "01234"
			}
