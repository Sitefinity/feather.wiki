Feather widgets use fields to build their views both for list and detail mode. According to your requirements, you can customize those fields either by changing the view of a specific field in a [single Dynamic content MVC widget](https://github.com/Sitefinity/feather/wiki/How-to-customize-the-view-of-the-Dynamic-content-MVC-widget) or [all Dynamic Content MVC widgets](https://github.com/Sitefinity/feather/wiki/How-to-change-the-view-of-a-specific-field-in-all-Dynamic-content-MVC-widgets). In some cases changing views is not enough if you need to add additional logic to the custom field. In that case the best approach is to create custom fields. The following article explains how to create custom field that inherits the **LongTextAreaField** and register the custom field using Dependency Injection.

1.Open the SitefinityWebApp in Visual Studio.

2.Right-click on the web application and select Add -> Class and name it  **CustomLongTextField**.

3.Inherit the LongTextAreaField base field class as shown below:

 ```
  public class CustomLongTextField : LongTextAreaField
 ```

4.Right-click on the SitefinityWebApp and add new folder with name *Templates*.

5.Right-click on the *Templates* folder, select Code -> Code file and name it *CustomLongTextAreaField.cshtml*

6.Add the following code in the content:

 ```html
﻿@model Telerik.Sitefinity.DynamicModules.Builder.Model.DynamicModuleField

@@*Start @Model.Name field*@@
<div>
   <strong>Custom html goes here</strong>
</div>
@@*End @Model.Name field*@@
 ```

7.Open the **CustomLongTextField.cs** and add the following code:

 ```
public class CustomLongTextField : LongTextAreaField
    {
        protected override string GetTemplatePath(DynamicModuleField field)
        {
            return CustomLongTextField.TemplatePath;
        }

        private const string TemplatePath = "~/Templates/CustomLongTextAreaField.cshtml";
    }
 ```

The code above registers new template for the custom field by overriding the GetTemplatePath method.

8.Next step is to register the custom field using Dependency Injection.

9.Open the global application class or if you do not have one right-click on the SitefinityWebApp and select Add -> Global application class.

10.Register to the **SystemManager.ApplicationStart** event as shown below:

```
        protected void Application_Start(object sender, EventArgs e)
        {
            SystemManager.ApplicationStart += SystemManager_ApplicationStart;
        }

        private void SystemManager_ApplicationStart(object sender, EventArgs e)
        {
        }

```

11.Use **ObjectFactory** class to register the new custom field:

 ```
        private void SystemManager_ApplicationStart(object sender, EventArgs e)
        {
            ObjectFactory.Container.RegisterType(typeof(Field), typeof(CustomLongTextField), typeof(LongTextAreaField).Name);
        }
 ```

The **ObjectFactory** is a special class in Sitefinity that wraps the **IUnityContainer**, part of the [Microsoft Practices Unity Application Block](http://msdn.microsoft.com/en-us/library/microsoft.practices.unity.aspx). We use the Unity Application Block for [Inversion of Control pattern](http://en.wikipedia.org/wiki/Inversion_of_control).

Build the application and from now on you can use the new field in the Dynamic content MVC widgets.