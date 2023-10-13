## Clasification
The objects can be classified by the roles/behavior they exhibit:
- **Structural Objects** - Long term wired objects
  - These are objects that once created will stay and provide a "structure" of your app. A lot of times are singletones but not always.
  - Examples: services, repositories, catalogs
- **Transfer Objects**
  - Input
  - Output
  - These are objects that exist to send information to a method and get the information back, but they are also short lived.


## God practices
- A function(method, component) should not receive and return Structural Objects. That is because the wiring is done at the beginning and that also forces the dependencies to be explicit.
- Always use constructor injection.
  - The need for setter/field injection show that there are circular dependencies.
  - A special form of circular dependency that is acceptable is one where one component is depending but can also create a second component: `new FirstComponent(){this.second = new SecondComponent(this);}`
  - Circular dependencies require a special lifecycle management: minimally in a form of creation and then registration and more often via a dependency injection framework.