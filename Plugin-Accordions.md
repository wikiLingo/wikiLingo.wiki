The "Accordions" plugin (plural) is meant to be used in conjunction with the "Accordion" (non-plural) plugin.  An example would be:

```
{ACCORDIONS()}
  {ACCORDION(title='Accordion Title 1')}
    expressions here...
  {ACCORDION}
  {ACCORDION(title='Accordion title 2')}
    expressions here...
  {ACCORDION}
{ACCORDIONS}
```

The Accordions plugin outputs an accordion menu in html using jQuery UI.