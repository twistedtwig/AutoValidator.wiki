# Example of how autoValidator could be be used in a DI framework.

In the start up of your application you can create an instance of `AutoValidation` and `MapperConfigurationExpression`.  This only needs to happen once in an application. 

You could then pass `AutoValidation`.`CreateFactoryFunc()` or .`CreateFactory()` (depending on your preference and DI framework) method to the DI framework to create instances of `IValidatorFactory` when required.  

The `CreateFactoryFunc` method returns a function that when invoked will create a factory.  This should save creating instances of the factory when they are not required.  Where as `CreateFactory` simply creates an instance of the factory when called.

For more info please see the examples folder