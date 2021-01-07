Here: Simple explanation of Form definition process Define -> FormBuilder -> Entity -> Property

# Idea
Form Definition is a low-code approach to build dynamic user interface without usage of html, css and javascript.
This low-code approach can be very useful for low budget projects or prototyping; it doesn't require extensive programming experience, and it can be used by citizen developers. However, projects with complex design and architecture can also benefit from dynamic SQL forms. 
In a simple way to create UI edit form or list form developer needs to "define form" - peek Entity Framework (EF) entity and to specify how each entity property should be rendered: hidden or visible, what type of control, editable or read-only, required or optional, etc. and all database manipulations will be done by Platz.SqlForms framework behind the scene.
For more complex scenarios developer can define validation logic, provide business rules, provide database queries by overriding default CRUD operations, and even use business objects instead of EF entities.

# Definition
Typical form definition is very similar to a standard EF model definition (EF ModelBuilder, EntityTypeBuilder and PropertyBuilder) where for each entity property developer can supply chain of methods that describes property:
```C#
            builder.Entity<Course>(e =>
            {
                e.Property(p => p.CourseID).IsPrimaryKey().IsUnique(); 

                e.Property(p => p.Title).IsRequired();

                e.Property(p => p.Credits).IsRequired();
            });
```
Defining forms developer will be able to use Visual Studio intellisense, the code will be type-safe and most of the errors will be found during compile-time.

### Prev Page: [Platz.SqlForms Flat Forms programming reference](/ProCodersPtyLtd/MasterDetailsDataEntry/wiki/Platz.SqlForms-Flat-Forms-programming-reference)
### Next Page: [DynamicEditFormBase](/ProCodersPtyLtd/MasterDetailsDataEntry/wiki/Flat-Forms:-DynamicEditFormBase)