## ValidationResult

The result object has two properties:

 * Boolean - Success
 * Dictionary<string, List<string>> - Errors

 An example error could be:

 ```javascript
 {
	success: false,
	errors: {
		{ 'email', {'invalid email'}},
		{ 'firstName', {'must not be null'}},
		{ 'age', { 'Must be at least 18', 'Must be less than 66' }}
	}
 }
 ```