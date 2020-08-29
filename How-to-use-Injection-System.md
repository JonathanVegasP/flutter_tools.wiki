# How to use the Injection System

### Functions
putSingleton<Type>: Register an instance globally

putLazy<Type>: Register and create the instance globally after first call

putFactory<Type>: Register and create the instance on every call

find<Type>: Return an instance based on Type

isRegistered<Type>: Check if the instance was registered

unRegister<Type>: Delete instance if is registered

reset: Delete all registered instances "Most used for tests"

### Example
```dart
//Get a global instance of injection
final injection = Injection();
//Create a method for register your instances
void initDependencies() {
injection.putLazy<int>(() => 0);
}
//Call where you want!
class Service {
final int counter = injection<int>();
}
```