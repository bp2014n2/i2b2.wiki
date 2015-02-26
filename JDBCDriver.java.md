## General
This is the central class of the driver and extends the java.sql.Driver class. If you want to connect your application with a database you need to create a new instance of this class which is dynamically done. You can connect your driver in 3 ways. Another interesting fact is that "DriverManager.getDriver(String url)" calls "acceptsURL(String url)". Therefore there are two methods - "isValidURL(String url)" (private) which is called when trying to connect and the already mentioned "acceptsURL(String url)".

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
#### AcceptsURL vs. isValidURL
As already mentioned acceptsURL is called by the DriverManager when trying to access the existing driver. You need to use a getter (getDriver) to do so. Therefore there is an identifier "jdbc:hpcc" to identify the driver in the pool of drivers.

IsValidURL is just a RegEx to proof that the assigned URL is a valid URI. It is used in the section among.
```java
public boolean acceptsURL(String url) throws SQLException {
    return ((url != null) && (url.equals("jdbc:hpcc")));
}

private boolean isValidURL(String url){
    Pattern ipAddressRegex = Pattern.compile("\\bhttps?://\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\b");
    Pattern urlNameRegex = Pattern.compile("\\bhttps?://[-a-zA-Z0-9+&@#/%?=~_|!:,.;]*[-a-zA-Z0-9+&@#/%=~_|]\\b");
    return ((url != null) && ((ipAddressRegex.matcher(url).matches()) || (urlNameRegex.matcher(url).matches())));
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
    if(isValidURL(url)){
    	if(url.contains("jdbc:hpcc;")){
    		url = url.replaceFirst("jdbc:hpcc;", "");
    	}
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
	    				if(!isValidURL(propertyValue)){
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
**Note:** Inside the if-statement inside of the loop one can assume that propertyKey is a String because driverProperties.keySet() only contains Strings. This is way one do not need to test whether propertyKey is an instance of Strig.