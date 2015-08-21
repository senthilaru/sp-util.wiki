### SP-Util
The core functionality of this tool is similar to the method toString() in a java domain object, but it scan the `@Mask`
annotation and masks the values of the confidential information.
It will scan through the object graph deeper and finds the `@Mask` annotation and manipulates the values.

**How to use**

1. Specify the annotation @Mask in the java domain object.
> Example:

> `public class UserInfo{`
>    `@Mask   `
>    `private String emailId;`
> `}`

2. Initialize the MaskLogger and use the toString method, pass the domain object.
> `UserInfo instance = new UserInfo();`
> `MaskLogger maskLogger= new MaskLogger();`
> `String maskedString = maskLogger.toString(instance);`

Note: If you using it in the spring application, initialize using below
> `<bean id="maskLogger" class="com.immibytes.util.log.MaskLogger"/>`
