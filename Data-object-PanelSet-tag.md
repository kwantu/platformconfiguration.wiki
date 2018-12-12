The panelSet is a more advanced layout concept that allows for the grouping of components and display objects. It allows for the creation of:

* tabs
* accordion
* wizard

![PanelSet tag schema](https://github.com/kwantu/platformconfiguration/blob/master/PanelSettag.png)

The panelSet user interface can be configured in accordions, tabs or wizard structure and on each pane (the visible area on all these different components) we can set a layout and on each layout we can place a label for text and elements for user controls.

So in the snippet below you can see that under panelType accordion is enabled (not commented) means the user interface will show accordion. If you comment accordion and open the tabs then the user interface will convert to tabular structure. There can be more than one panel each panel relates to one visible area of the accordion or tab or wizard which ever is selected.

A panel has an id which has to any text but unique across the configuration file. The panel may be hidden, or visible with a show attribute.

```XML
<display show="true">
```
The label of panel which is the term / label on the accordion panel can be specified.
```XML
<label>
      <i18n xml:lang="en">General Information</i18n>
      <i18n xml:lang="pt">General Information</i18n>
</label>
```


