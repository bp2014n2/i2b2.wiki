##### General
This is the central class of the driver. If you want to connect your application with a database you need to create a new instance of this class which is dynamically done. You can connect your driver in 3 ways. Another interesting fact is that "DriverManager.getDriver(String url)" calls "acceptsURL(String url)". Therefore there are two methods - "isValidURL(String url)" (private) which is called when trying to connect and the already mentioned "acceptsURL(String url)".

##### Code Review
`String test`