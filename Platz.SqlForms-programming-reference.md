# Installation

# Usage

# Form Definition

## DetailsForm< TContext >

#### Namespace: 

`using Platz.SqlForms;`

#### Declaration: 

```
public abstract class DetailsForm< TContext > : IModelDefinitionForm
        where TContext : DbContext
```

Base class to create a Dynamic Form definition.

#### Parameters:

DetailsForm accepts `TContext `template parameter, it should be a class that based on Entity Framework `DbContext`

#### Define - abstract method

`protected abstract void Define(FormBuilder builder);`

This method should be implemented in the Dynamic Form class that is inherited from `DetailsForm<TContext>`. The method accepts only one parameter `FormBuilder builder`. The following example shows how to use it:

```C#
        protected override void Define(FormBuilder builder)
        {
            builder.Entity<Department>(e =>
            {
                e.Property(p => p.DepartmentId).IsFilter().IsUnique();
            });
        }

```






# Form Definition - related programming objects

## IModelDefinitionForm

A public interface that defines methods that Dynamic Form should realize. All methods are realized in abstract class `DetailsForm< TContext >` that should be used as a base class for all Dynamic Form definitions. Interface `IModelDefinitionForm` is not supposed to be used directly. 


# Razor components
