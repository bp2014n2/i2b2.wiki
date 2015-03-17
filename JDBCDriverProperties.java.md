## General
This is the new implemented property class which extends the java.util.Properties. In contrast to the Properties class it has a hash map containing all default values. In fact this also helps to validate the input data. 

## Code Review
#### The default value hash map
```java
private static HashMap<String, String[]> defaultProperties = new HashMap<String, String[]>(){
	private static final long serialVersionUID = 1L;
	{
		put("ConnectTimeoutMilli", 	new String[]{"5000","HPCC requests connection time out value in milliseconds."});
		put("ReadTimeoutMilli", 	new String[]{"15000","HPCC requests connection read time out value in milliseconds."});
		put("LazyLoad", 			new String[]{"true","If disabled, all HPCC metadata loaded and cached at connect time; otherwise HPCC file, and published query info is loaded on-demand."});
		put("EclResultLimit", 		new String[]{"100","Default limit on number of result records returned."});
		put("TraceLevel", 			new String[]{HPCCJDBCUtils.defaultLogLevel.getName(),	"Logging level (java.util.logging.level)."});
		put("TraceToFile", 			new String[]{"false","false -> System.out, true -> " + HPCCJDBCUtils.workingDir +  HPCCJDBCUtils.traceFileName});
		put("TargetCluster", 		new String[]{"hthor","Target cluster on which to execute ECL code."});
		put("QuerySet", 			new String[]{"hthor","Queryset from which published query (Stored Procedure) is chosen."});
		put("PageSize", 			new String[]{"100","Number of HPCC data files (DB tables) or HPCC published queries (DB Stored Procs) displayed."});
		put("PageOffset", 			new String[]{"0","Starting HPCC data file or HPCC published queries displayed."});
		put("password", 			new String[]{"hpccdemo","HPCC password (*Use JDBC client secure interface if available*)."});
		put("username", 			new String[]{"hpccdemo","HPCC username (*Use JDBC client secure interface if available*)."});
		put("WsECLDirectPort", 		new String[]{"8010","WsECLDirect port (required if HPCC configuration does not use default port)."});
		put("WsECLPort", 			new String[]{"8002","WsECL port (required if HPCC configuration does not use default port)."});
		put("WsECLWatchPort", 		new String[]{"8010","WsECLWatch port (required if HPCC configuration does not use default port)."});
		put("ServerAddress", 		new String[]{DEFAULT_SERVER_ADDRESS, "Target HPCC ESP Address (used to contact WsECLWatch, WsECLDirect, or WsECL if override not specified)."});
		put("WsECLWatchAddress", 	new String[]{DEFAULT_SERVER_ADDRESS, "WsECLWatch address (required if different than ServerAddress)."});
		put("WsECLAddress", 		new String[]{DEFAULT_SERVER_ADDRESS, "WsECLAddress Address (required if different than ServerAddress)."});
		put("WsECLDirectAddress", 	new String[]{DEFAULT_SERVER_ADDRESS, "WsECLDirect Address (required if different than ServerAddress)."});
		put("Basic Auth", 			new String[]{"This property is set in either case by the connect method!", "Basic Authentication is created at run-time level (from username and password)"});
	}
};
```
#### Constructor & Initialization & Reset
There is no magic over here. The Properties constructor is called and afterwards the created instance of HPCCDriverProperties is prefilled with the default values (initiliazeProperties). If you reset the driver properties it is just a reset to the default values which is in fact just another initialization.
```java
public HPCCDriverProperties(){
	super();
	this.initializeProperties();
}

public void initializeProperties() {
	for(String key : defaultProperties.keySet()){
		this.setProperty(key, defaultProperties.get(key)[DEFAULT_VALUE]);
	}
}

public void reset() {
	this.initializeProperties();
}
```
#### Validating the input & get value from key
To always receive a String when calling getProperty there is a getProperty method which just casts the super getProperty method.

There is a white list principle used to validate the input when trying to set properties (i.e. only properties which are in the default value hash map are set). This leads to the fact that there will never be more than defaultProperties.size() values in HPCCDriverProperties.
```java
public Object setProperty(Object key, Object value){
	boolean isInDefaultProperies = defaultProperties.containsKey(key);
	if(isInDefaultProperies){
		super.setProperty(key, value);
	}
	return isInDefaultProperies;
}

public String getProperty(String key){
	return (String) super.getProperty(key);
} 
```
#### Get properties info
The getProperties() method lazy initializes the DriverPropertyInfo array which is returned to the caller. Therefore the array always contains the newest information of the HPCCDriverProperties (the propertyValue is taken from the current HPCCDriverProperties of the driver). "Description" is taken from the default value hash map. All other values don't change over time but are still computed every time the method is called ("Required", "Choices" (for LazyLoad)). Why? This is a trade off between readability and performance.
```java
public DriverPropertyInfo[] getProperties(){
	return this.createPropertyInfo();
}

private DriverPropertyInfo[] createPropertyInfo(){
	
	DriverPropertyInfo[] propertyInformation = new DriverPropertyInfo[this.size()];
	int propertyCount = 0;
	
	for(String propertyName : defaultProperties.keySet()){
		String propertyValue = (String) this.getProperty(propertyName);
		String defaultValue = defaultProperties.get(propertyName)[DEFAULT_VALUE];
		String propertyDescription = defaultProperties.get(propertyName)[DESCRIPTION]+"(default: "+defaultValue+")";
		
		propertyInformation[propertyCount] = new DriverPropertyInfo(propertyName, propertyValue);
		propertyInformation[propertyCount].description = propertyDescription;
		propertyInformation[propertyCount].required = propertyName.equals("ServerAddress");
		
		if(propertyName.equals("LazyLoad")){
			propertyInformation[propertyCount].choices = new String [] {"true", "false"};
		}
		
		propertyCount++;
	}
	
	return propertyInformation;
}	
```