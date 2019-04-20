todo what is the result object, how does it work, what will it return on success and error



##ValidationResult

The result object has two proprties:

 * Boolean - Success
 * Dictionary<string, string> - Errors

 An example error could be:

 ```javascript
 {
	success: false,
	errors: {
		{ 'email', 'invalid email'},
		{ 'firstName', 'must not be null'},
		{ 'age', 'Must be at least 18'}
	}
 }
 ```