Use this widget to give the opportunity to your users to easily share the page they have opened. If you drop the Social Share widget on the page, a list of icons of social networks will appear as page sharing options. 

## Configure Social Share widget
To configure the Social Share widget, perform the following:  
1. Drag the widget on your page  
2. Click Edit button in the upper-right corner of the widget.  
    The Social Share window appears.  
3. To add or remove sharing option for the page, select or deselect the checkboxes.  
    You can add various social networks as well as an e-mail link.  
4. Choose a template of how to display the sharing options:  
a. As Social Share icons.  
b. As Social Share Icons with text.    
5. Click Save. 
The Social Share window closes and the widget is configured to display the sharing options you have selected. 

## Change basic settings
To change default basic setting for the Social Share widget go to  
_Administration -> Settings -> Global Settings -> Social sharing._  
This setting is valid for all MVC widgets (Content Block, News, etc.), that have the option **EnableSocialSharing** in the Advanced mode widget settings, set to **True**.

## Create new widget template
### From the backend
To create new widget template for the Social Share widget go to  
_Design -> Widget Templates -> Create a template_  
and choose Social Share (MVC) from the dropdown. It should appear in the templates dropdown of the designer, when opening Social Share widget for Edit.
### In the file system
Another way to create new widget template is to add it directly in the file system. Go to the project folder and navigate to _~\ResourcePackages\Bootstrap\MVC\Views\SocialShare_. Add the new view for the SocialShare as a .cshtml file. This will create a new SocialShare widget template for pages, based on Bootstrap page templates. It should appear in the templates dropdown of the designer, when opening Social Share widget for Edit.  
If you are using a different frontend package, place the new view in the corresponding package folder or in _~\MVC\Views\SocialShare_ to make it available for all packages.