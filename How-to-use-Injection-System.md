How to use the Injection System

```dart
//Create get a global instance of injection
final injection = Injection();
//Create a method for register your instances
void initDependencies() {
injection.putLazy<Map>(() => HashMap());
}
//Call where you want!
class Service {
final Map map = injection<Map>();
}
```