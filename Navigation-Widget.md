Use this widget to display website navigation with MVC. The widget displays only visible pages. 

After you have dragged the Navigation widget on your page you must configure it to display navigation links. 

###Navigation view

1.Click Edit button in the upper-right corner of the widget.
The Navigation designer view appears.

2.Choose which pages to display in the navigation, by selecting one of the following:

* Top-level pages (and their child-pages if template allows)

    The Navigation widget displays links to pages that are at top level in the structure of pages and have no parent.

* All pages under particular page

    The system displays links to pages that are children of only one particular page.
    * To select the page, click _Select page_ button.
    * In the treeview that appears, select the parent page and click _Done selecting_.

* All pages under currently opened page

    The system displays links to pages that are children of the currently opened page.

* All sibling pages of currently opened page

    The system displays links to pages that are siblings of the currently opened page.

* Custom selection of pages…

    The system displays links only to pages that you select.
    * To select pages for the navigation, click _Select pages_ button.
    The _Select Pages_ window appears.
    * In the treeview that appears, select the checkboxes of the pages, which you want to be part of the navigation.
    * When finished, click _Done selecting_.

3.For navigation templates that have more than one level of navigation, you can setup the depth of the navigation nodes.

Under Levels to include, select one of the following:

* All

When you select a parent or a group page, the system always displays its children pages.

* Number

The system displays the children pages only up to the level you have selected in the dropdown box.
For example, if you have selected 2, the system displays only top level pages and their children.

4.Select the template used for the navigation.

In Template dropdown box, choose one of the following:

* Horizontal

The system displays links to the pages horizontally (one next to the other).

* Vertical

The system displays links to the pages vertically. There is no hierarchy.

* Tabs

The system displays links to the pages horizontally. If you select a parent page or a group page, the system displays all children pages in a tabstrip.

* Sitemap

The system displays links to top level pages horizontally. If a top level page is a parent page or a group page, containing other pages, they are displayed in a column below their parent page. Only the first two levels of hierarchy are displayed.

5.Responsive design

You can apply responsive design for the Navigation widget only. This way its appearance will be different for different devices, used to view the website. See for more information.

6.Apply additional Css classes to the Navigation widget.

You do this by specifying the class names under the More options section.

###Advanced properties

You can specify additional properties to the control by clicking the Advanced button in the designer. 

1.CssClass

If you specify any css class in the Simple view, the value will be copied in the Advanced view.

2.LevelsToInclude

If you specify any value different that 1 in the Simple view, it will be copied in the Advanced view.

3.SelectionMode

This property reflects the value that is selected from the Display.. section in Simple view. Possible values:

- TopLevelPages
- CurrentPageChildren
- CurrentPageSiblings

4.ShowParentPage

Default value is False. When set to True, you will be able to see the parent page in the navigation.

5.TemplateName

Reflects the selection in the Template dropdown in the Simple view.
