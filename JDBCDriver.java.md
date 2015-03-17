## General
This is the central class of the driver and extends the java.sql.Driver class. If you want to connect your application with a database you need to create a new instance of this class which is dynamically done. You can connect your driver in 3 ways. "DriverManager.getDriver(String url)" trys to find a driver which accepts the given URL and stops searching when finding one (it seems obvious but getDriver automatically calls the acceptsURL method).

## Code Review
#### Dynamic creation of a driver
```java
// Called by Class.forName("connectionManagement.HPCCDriver");
static{
    try{
    	HPCCDriver driver = new HPCCDriver();
        DriverManager.registerDriver(driver);
        traceOutLine("Driver registered");
    }
    catch (SQLException sqlException){
      	sqlException.printStackTrace();
    }
}

public HPCCDriver(){
    this.driverProperties = new HPCCDriverProperties();
}
```
#### AcceptsURL
- [[URLs in JDBC]]
```java
private boolean acceptsURL(String url){
    Pattern ipAddressRegex = Pattern.compile("\\bjdbc:hpcc://\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\b");
    Pattern urlNameRegex = Pattern.compile("\\bjdbc:hpcc://[-a-zA-Z0-9+&@#/%?=~_|!:,.;]*[-a-zA-Z0-9+&@#/%=~_|]\\b");
    return ((url != null) && ((ipAddressRegex.matcher(url).matches()) || (urlNameRegex.matcher(url).matches())));
}
```

#### Reset Properties
You can just reset the driver's own properties by calling resetProperties(). This just calls the properties' reset() function.
```java
public void resetProperties(){
	driverProperties.reset();
}
```

#### Establish a connection in one of the 3 following ways
Especially the third way implements a completely new logic to set the properties. By creating the HPCCDriverProperties in the section above all default values are already set in the properties. So in contrast to the version before this implementation sets the properties the other way around. Only if there is a property in the asigned properties parameter overwrite the existing (default) value (Version before: set properties assigned in parameter; iterate over all properties in the driver and check whether a value is set; if not set the default value).
Moreover a it's important to know that the assigned properties should not contain "ServerAddress" - the url where the driver should connect to. **IT NEEDS TO BE SET IN URL!** This why there is no 4th method like "connect(Properties properties)".

**The main work this connect method does is to validate the input data.**

... and setting it if valid.

```java
/* First way */
public Connection connect (){
    return new HPCCConnection(driverProperties);
}

/* Second way */
public Connection connect(String url){
    return this.connect(url, null);
}

/* Third way */
public Connection connect(String url, Properties properties){
    if(acceptsURL(url)){
    	for(String property : driverProperties.getAllPropertiesUsingServerAddress()){
    		driverProperties.setProperty(property, url);
    	}
    }else{
    	traceOutLine(url +" has the wrong format (e.g. missing protocol)");
    }
       
    if(properties != null){
    	for(Object propertyKey : properties.keySet()){
    		if((driverProperties.keySet().contains(propertyKey) && !propertyKey.equals("ServerAddress")) || (propertyKey.equals("user"))){
	    		String propertyValue = properties.getProperty((String) propertyKey);
	    		String defaultValue = driverProperties.getProperty((String) propertyKey);
	    		switch((String)propertyKey){
	    			case "WsECLWatchAddress":
	    			case "WsECLAddress":
	    			case "WsECLDirectAddress":
	    				if(!acceptsURL(propertyValue)){
	    					traceOutLine(propertyValue +" is not a valid URL for "+propertyKey, defaultValue);
	    					continue;
	    				}
	    				break;
	    			case "PageSize":
	    			case "PageOffset":
	    			case "ConnectTimeoutMilli":
	    			case "ReadTimeoutMilli":
	    				if(!HPCCJDBCUtils.isNumeric(propertyValue)){
	    					traceOutLine(propertyValue +" is not a number and not valid for "+propertyKey, defaultValue);
	    					continue;
	    				}
	    				break;
	    			case "EclResultLimit":
	    				if(!HPCCJDBCUtils.isNumeric(propertyValue) && !propertyValue.equals("ALL")){
	    					traceOutLine(propertyValue +" is not a valid value for "+propertyKey, defaultValue);
	    					continue;
	    				}
	    				break;
	    			case "user":
	    				propertyKey += "name";
	    				break;
	    			case "TraceLevel":
	    				HPCCJDBCUtils.initTracing(propertyValue, Boolean.parseBoolean(properties.getProperty("TraceToFile")));
	       		}
	    		driverProperties.setProperty((String) propertyKey, propertyValue);
	    	}
	    }
    }
    
	driverProperties.setProperty("Basic Auth", HPCCConnection.createBasicAuth(driverProperties.getProperty("username"), driverProperties.getProperty("password")));

	traceOutLine("Connecting to " + driverProperties.getProperty("ServerAddress"));
    return new HPCCConnection(driverProperties);
}
```
**Note:** Inside of the loop one can assume that propertyKey is a String because driverProperties.keySet() only contains Strings. This is why one do not need to test whether propertyKey is an instance of String.