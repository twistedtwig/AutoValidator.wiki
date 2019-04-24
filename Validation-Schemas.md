 # Validation Schemas

Schema validations are defined in Profiles (`ClassValidationProfile`).  A profile can contain one or more mappings for classes.  The following example defines two schemas, for `Model1` and `Model2`.

```c#
public class MultipleMappingsProfile : ClassValidationProfile
{
    public MultipleMappingsProfile()
    {
        CreateMap<Model1>()
            .ForMember(x => x.Age, (age, exp) => exp.MinValue(age, 18, null))
            .ForMember(x => x.Age, (age, exp) => exp.MaxValue(age, 65, null))
            .ForMember(x => x.Name, (name, exp) => exp.NotNullOrEmpty(name, null));

        CreateMap<Model2>()
            .ForMember(x => x.Category, (cat, exp) => exp.NotNullOrEmpty(cat, null))
            .ForMember(x => x.Number, (num, exp) => exp.MinValue(num, 5, null))
            .ForMember(x => x.EmailAddress, (email, exp) => exp.IsEmailAddress(email, null));
    }
}
```

When your `MapperConfigurationExpression` is created and profiles are added, all of the schemas defined in the profiles are collated and passed to the factory.
