todo write up MapperConfiguration and expressions setup


# What is MapperConfiguration?

`MapperConfiguration` is what you use to setup your model mappings.  This is only required if you want to use schema validation.  It allows you to define how your models should be checked to see if they are valid or not.

## How do I set it up?

The setup only needs to happen once in your application, (assuming you keep a reference to the configuration or factory to create validators later).

You can create a `MapperConfigurationExpression` object and setup its values, then pass that to the `MapperConfiguration` or you can use the inline expression to define the expression in the `MapperConfiguration` constructor:

```c#
var config = new MapperConfiguration(cfg =>
{
  cfg.AddProfile<Profile2>();
});
```

## MapperConfigurationExpression options

```c#
void AddProfile<TProfile>() where TProfile : IClassValidationProfile, new();
void AddProfile(Type profileType);
void AddProfiles(Assembly assemblyToScan);
void AddProfiles(IEnumerable<Assembly> assembliesToScan);
```

## How to use MappperConfiguration

You have two options with the mapper configuration.

1) Create Factory
2) Create function that points to the creation of a Factory.

At this point you can create a factory and use that to create your validators as required.



