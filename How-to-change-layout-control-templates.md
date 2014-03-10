The templates of the layout controls that are in the new "HTML Layouts" section can be easily replaced by creating HTML files inside a specific folder in the web application structure. The folder is:
`~/LayoutControlTemplates`

For example if you create an HTML file with the following content:
```HTML
    <h1>My Custom HTML Layout</h1>
    <div class="sf_colsOut sf_2cols_1_25">
        <div class="sf_colsIn sf_2cols_1in_25">
            
        </div>
    </div>
    <div class="sf_colsOut sf_2cols_2_75">
        <div class="sf_colsIn sf_2cols_2in_75">
        
        </div>
    </div>
```
The classes in this sample are usually include by default in Sitefinity by its current theme.

And save it as
`~/LayoutControlTemplates/Column2Template1.html`
you will see "My Custom HTML Layout" text when you drop a "25% + 75%" layout control to the page. It's called "Column2Template1" because this is the first layout control in the toolbox that has 2 columns. To change the "33% + 67%" template your file has to be named "Column2Template2".