Once `AutoValidation` has been setup and configured with `ValidatorConfigurationExpression` (see for more details)[https://github.com/twistedtwig/AutoValidator/wiki/Mapper-Configuration-Setup].

`AutoValidation` can assert if all profiles are correct, calling `AssertExpressionsAreValid()`;

If there is an error, `ConfigurationExpressionException` will be thrown. Which will contain a list of errors `IEnumerable<ProfileExpressionValidationResult>` so that a developer will be able to fix the error(s).

Assuming any unit tests exist for your project we would suggest that this assertion is added to the tests so it is obvious when something is broken.
