# Feather 1.1.30

## What's new
* [Social Share Widget](Social-Share-Widget)

## What's fixed
#####Dynamic content selector
* Changing providers is not cleaning the "Selected" section

##### DateTime selector
* DateTime picker displays 12H mode even if the sf-show-meridian attribute is set to false.
* DateTime picker hours and minutes are broken if you add the corresponding attribute in the html.

##### Pages selector 
* You cannot uncheck selected items when your site is in Multilingual mode.
* The selected item is not visible when open the selector.

##### Dynamic content MVC widgets
* If you change the identifier of the parent dynamic content type then the "parent" selector in the dynamic content widget's designer of child dynamic content type displays the GUIDs instead of the titles of the parent dynamic content items.