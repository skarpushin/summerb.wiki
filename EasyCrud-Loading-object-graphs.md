# Loading object graphs
* Although it's not an O/R-mapping framework EasyCrud has facilities to load object graphs. It's called `DataSetLoader` ([javadoc](https://static.javadoc.io/com.github.skarpushin/summerb/2.5.18/org/summerb/approaches/jdbccrud/api/relations/DataSetLoader.html))
* MAJOR guideline behind design of this functionality was to be non-disruptive, thus no changes to DTOs, Service or other parts of EasyCrud required to make it work
* Instance of the `DataSet` ([javadoc](https://static.javadoc.io/com.github.skarpushin/summerb/2.5.18/org/summerb/approaches/jdbccrud/api/dto/datapackage/DataSet.html), [src](https://github.com/skarpushin/summerb/blob/master/src/summerb/src/main/java/org/summerb/approaches/jdbccrud/api/dto/datapackage/DataSet.java)) is populated with all loaded entities.
* All loaded rows are placed into maps. See `DataTable` ([javadoc](https://static.javadoc.io/com.github.skarpushin/summerb/2.5.18/org/summerb/approaches/jdbccrud/api/dto/datapackage/DataTable.html), [src](https://github.com/skarpushin/summerb/blob/master/src/summerb/src/main/java/org/summerb/approaches/jdbccrud/api/dto/datapackage/DataTable.java))
* In order to track one-to-many references you can use `DataTable#backRefs` (any ideas how to make it nicer?)
* Essential requirement for this mechanism to work is to define references between rows. Use `Ref` ([javadoc](https://static.javadoc.io/com.github.skarpushin/summerb/2.5.18/org/summerb/approaches/jdbccrud/api/dto/relations/Ref.html)) for that
* All `Ref` must be resolvable by instance of `ReferencesRegistry` ([javadoc](https://static.javadoc.io/com.github.skarpushin/summerb/2.5.18/org/summerb/approaches/jdbccrud/api/relations/ReferencesRegistry.html)), i.e. you can use simple `ReferencesRegistryPredefinedImpl` ([javadoc](https://static.javadoc.io/com.github.skarpushin/summerb/2.5.18/org/summerb/approaches/jdbccrud/impl/relations/ReferencesRegistryPredefinedImpl.html))
* All Services also must be resolvable using impl of `EasyCrudServiceResolver` ([javadoc](https://static.javadoc.io/com.github.skarpushin/summerb/2.5.18/org/summerb/approaches/jdbccrud/api/EasyCrudServiceResolver.html)). You can use provided impl `EasyCrudServiceResolverSpringImpl` [javadoc](https://static.javadoc.io/com.github.skarpushin/summerb/2.5.18/org/summerb/approaches/jdbccrud/impl/EasyCrudServiceResolverSpringImpl.html)

## Using DataSet
### Configuring Refs
Here is an example how `ReferencesRegistry` can be implemented:
```java
public class Refs extends ReferencesRegistryPredefinedImpl {
	public static final Ref deviceToEnv = new Ref("deviceEnv", 
		"term.device", "envId", "term.environment", "id",
		RelationType.PartOf, RefQuantity.Many2One);

	public static final Ref envToDevices = new Ref("envDevices", 
		"term.environment", "id", "term.device", "envId",
		RelationType.Aggregates, RefQuantity.One2Many);

	public Refs() {
		super(new Ref[] { deviceToEnv, envToDevices });
	}
}
```
NOTE 1: As you can see same reference is described here from both directions from `environment` to `device` and vice versa. You don't have to do it same way - specify only those references you'll want to be automatically resolved when loading object graphs. The reason why I have both directions described here is because:
* sometimes I have instance of `environment` at hand and I want to load all `devices` which belong to this environment. 
* in other cases I have list of `devices` at hand and I need to load referenced `environments`

NOTE 2: `RelationType` enum is really not affecting functionality at this time, it's reserved for future improvements. 

### Configuring beans
It could be as simple as just declaring couple Spring beans, i.e.:
```xml
<bean class="org.summerb.approaches.jdbccrud.impl.EasyCrudServiceResolverSpringImpl" />
<bean class="org.summerb.approaches.jdbccrud.impl.relations.DataSetLoaderImpl" />
<bean class="ru.skarpushin.smarthome.devicesgate.services.envconfig.rows.Refs" />
```

### Example use:
```java
DataSet dataSet = new DataSet();
dataSetLoader.loadObjectAndItsRefs(envId, "term.environment", 
	dataSet, Refs.envToDevices, Refs.deviceAssets);
EnvironmentRow envRow = (EnvironmentRow) dataSet.get("term.environment").find(envId);
List<DeviceRow> deviceRows = EasyCrudDomUtils.buildReferencedObjectsList(
	dataSet, envRow, Refs.envToDevices, DeviceRow.class, x -> x);
```
NOTE:
* You can specify multiple references to resolve. Notice how `Refs.deviceAssets` is just added as another value to var args array
* Every time we're referring to entity type we use `messageCode` the very same one that is returned by `EasyCrudService#getEntityTypeMessageCode`
* When traversing one-to-many relations it's easier to get list of referencees using provided helper method `EasyCrudDomUtils.buildReferencedObjectsList` ([javadoc](https://static.javadoc.io/com.github.skarpushin/summerb/2.5.18/org/summerb/approaches/jdbccrud/impl/relations/EasyCrudDomUtils.html#buildReferencedObjectsList-org.summerb.approaches.jdbccrud.api.dto.datapackage.DataSet-TSrcDto-org.summerb.approaches.jdbccrud.api.dto.relations.Ref-java.lang.Class-java.util.function.Function-)). It also allows you to convert data before return (in case you want to build DOM from DTOs)

## Using Domain Object Model
Why?
* Instead of working with plain structure of `DataSet` you can create Domain Object Model structure
* This case is useful when you want to have a list of child objects or you want to have an instance of actual referenced object instead of it's id

In order to make it work you need to:
1. Create classes which will represent your DOM structure
2. Each DOM class must extend corresponding DTO class
3. Add fields to DOM classes which will represent references
4. Use `DomLoader` ([javadoc](https://static.javadoc.io/com.github.skarpushin/summerb/2.5.18/org/summerb/approaches/jdbccrud/api/relations/DomLoader.html)) to load and populate DOM

Example:
```java
public class Device extends DeviceRow {
	private Env env;
	private List<Asset> assets;
	// getters and setters omitted
}

public class Env extends EnvironmentRow {
	private List<Device> devices;
}

// DomLoader is initialized like this
DomLoader domLoader = new DomLoaderImpl(dataSetLoader, easyCrudServiceResolver);

// somewhere in controller or other backend code
Env env = domLoader.load(Env.class, envId, Refs.envToDevices);
```
