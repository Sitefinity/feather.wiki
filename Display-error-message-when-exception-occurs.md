In some cases it is required to show information to the user if exception occurs when using MVC widget. 

Feather checks if error message should be displayed depending on the configuration of your project made in web.config file. This should be specified in <customErrors> section as described [here](http://msdn.microsoft.com/en-us/library/h0hfz6fc%28v=vs.71%29.aspx).


Depending on the web.config setting Feather will behave as following:

•	Error message will be displayed for all failing controllers:

    <system.web>
        <customErrors mode="Off"></customErrors>
    </system.web>

•	No error message will be displayed if exception occur:

    <system.web>
        <customErrors mode="On"></customErrors>
    </system.web>

•	No error message will be displayed to remote clients; Error message will be available for local clients:
    
    <system.web>
        <customErrors mode="RemoteOnly"></customErrors>
    </system.web>



