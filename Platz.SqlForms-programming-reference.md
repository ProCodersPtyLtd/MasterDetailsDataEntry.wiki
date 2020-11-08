# Installation

Platz.SqlForms framework is supposed to be installed using the NuGet package that can be found in Visual Studio Package Manager, the official link is:
https://www.nuget.org/packages/Platz.SqlForms

# Usage

To use Platz.SqlForms framework you will need to do these steps:
1. Create a Dynamic Form definition - a class that is inherited from `DetailsForm<TContext>`
1. Use one of the available Platz.SqlForms razor components on Blazor page to render the created Dynamic Form definition

# Form Definition

## DetailsForm< TContext >

#### Namespace: 

`using Platz.SqlForms;`

#### Declaration: 

```C#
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

## FormBuilder

#### Namespace: 

`using Platz.SqlForms;`

#### Declaration: 

```C#
public class FormBuilder
```

FormBuilder class is used to organize the fluent flow definition of a Dynamic Form.

### Entity< TEntity > - method

```C#
public virtual FormBuilder Entity<TEntity>([NotNullAttribute] Action<FormEntityTypeBuilder<TEntity>> buildAction) where TEntity : class
```

This method should be used to supply the Entity Framework entity and its property definitions. The method accepts `TEntity` template parameter. The method accepts `buildAction` parameter (not null). It is supposed to be a lambda expression (see example).

The return type is `FormBuilder`, and you can add execution of other `FormBuilder` methods to the chain, for example:

```C#
        protected override void Define(FormBuilder builder)
        {
            builder.Entity<Department>(
            // lambda expression
            e =>
            {
                e.Property(p => p.DepartmentId).IsFilter().IsUnique();
            })
            // another method in the chain
            .IsMaster();
        }
```
### IsMaster - method

```C#
public virtual FormBuilder IsMaster()
```

This method tells Platz.SqlForms framework that the last defined entity is a Master entity, the framework will recognize it as Master when rendering `FormMasterDetailsComponent` razor control. 

This method is supposed to be used only after `Entity<TEntity>` method in one chain, see the example above.




## FormEntityTypeBuilder< TEntity >

#### Namespace: 

`using Platz.SqlForms;`

#### Declaration: 

```C#
public class FormEntityTypeBuilder<TEntity> : FormEntityTypeBuilder where TEntity : class
```

FormEntityTypeBuilder is used for defining particular properties in the Entity.

### Property< TProperty > - method

```C#
public virtual FieldBuilder<TProperty> Property<TProperty>([NotNullAttribute] Expression<Func<TEntity, TProperty>> propertyExpression)
```







# Form Definition - related programming objects

## IModelDefinitionForm

A public interface that defines methods that Dynamic Form should realize. All methods are realized in abstract class `DetailsForm< TContext >` that should be used as a base class for all Dynamic Form definitions. Interface `IModelDefinitionForm` is not supposed to be used directly. 


# Razor components
