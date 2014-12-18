<<<<<<< HEAD
MVC Dynamic content widgets are displayed through templates for List and Detail views. Each of the templates is built using different types of fields. The following article demonstrates how to change the view of a particular field for a single dynamic content MVC widget. You can also change the view of a field for all dynamic content MVC widgets. For more information, see [How to change the view of a specific field for all Dynamic content MVC widgets](https://github.com/Sitefinity/feather/wiki/How-to-change-the-view-of-a-specific-field-in-all-Dynamic-content-MVC-widgets).
=======
MVC Dynamic content widgets are displayed through templates for List and Detail views. Each of the templates is built using different types of fields. The following article demonstrates how to change the view of a particular field for a single dynamic content MVC widget. You can also change the view of a field for all dynamic content MVC widgets. For more information, see [How to change the view of a specific field for all Dynamic content MVC widgets](How-to-change-the-view-of-a-specific-field-in-all-Dynamic-content-MVC-widgets).
>>>>>>> 0cb90749055fcccef21bc7a0e5f9dbfd2b00c072

**PREREQUISITES**: You have downloaded the Traveling Agency Feather Sandbox.

1.Go to *Design -> Widget Templates* from the backend navigation menu

2.Find the **Detail.Festival** template and click to open it.

3.Find the @*Start Address field*@ in the template markup

4.Change the field markup as highlighted below:

 ```

@*Start Address field*@
<div>
    <strong><div style="color: red;"> Address :</div></strong>
	@if(!string.IsNullOrEmpty(Model.Item.Fields.Address.CountryCode))
	{
    <div>
       <strong>
        <address>
            @Model.Item.GetAddressString("Address", "#=Street# #=City# #=State# #=Country#")
        </address>
      </strong>
    </div>
	}
</div>

....

@*End Address field*@
 ```

5.Save changes

6.Navigate to the **Festivals** page on the front-end

7.Click on the **Rose festival** 

As a result you will be redirected to the detail view of the widget and you can see your customized Address field:

![Image title](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/AddressFieldCustomizedView.JPG)
