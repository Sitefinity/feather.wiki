While working with MVC widgets, you might encounter exceptions or errors. In such cases, Feather checks whether an error message with relevant information needs to be displayed. This depends on how you configured your project in the web.config file, specifically in the < customErrors> section.
For more information about project error configuration, see [< customErrors> Element](http://msdn.microsoft.com/en-us/library/h0hfz6fc%28v=vs.71%29.aspx).

Following is a list with error scenarios and the respective error configurations:

•	An error message is displayed for all failing controllers:

    <system.web>
        <customErrors mode="Off"></customErrors>
    </system.web>

•	No error message is displayed in case an exception occurs:

    <system.web>
        <customErrors mode="On"></customErrors>
    </system.web>

•	No error message is displayed to remote clients. An error message is displayed only to local clients:
    
    <system.web>
        <customErrors mode="RemoteOnly"></customErrors>
    </system.web>



