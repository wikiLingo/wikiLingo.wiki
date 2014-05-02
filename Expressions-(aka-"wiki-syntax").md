So you want to learn the nuts and bolt behind the WYSIWYG environment?  In wikiLingo, this "wiki syntax" has a name, we call it: "expressions".  There are several different types of expressions.

# Basic Expressions:
Basic expressions generally do somewhat basic tasks, like: links, variables, styles, etc.
## Bold
`__Text__`

## Center
`::Text::`

## Code
`-+Text+-`

## Code with highlighting (using CodeMirror)
`-+lang`<br />
`Text`<br />
`+-`<br />

### Code with Highlighting example for csharp
`-+csharp`<br />
`class MyClass`<br />
`{`<br />
`}`<br />
`+-`

## Color
`~~Color:Text~~`

## Comment
`/*Text*/`

## FutureLink-Protocol PastLink
`@FLP(clipboard-data-here)`<br />
`Text`<br />
`@)`

## Header 1
`!Text`

## Header 2
`!!Text`

## Header 3
`!!!Text`

## Header 4
`!!!!Text`

## Header 5
`!!!!!Text`

## Header 6
`!!!!!!Text`

## Italic
`''Text''`

## Not Parsed
`-~Text~-`

## Lists (Unordered)
`*Item`<br />
`*Item`<br />
`**Item at 2 indent`<br />
`******************** Item at whatever indent I want ;)`<br />
`**Item`

## Lists (Ordered)
`#Item 1.1`<br />
`#Item 1.2`<br />
`##Item 2.1`<br />
`####################Item N.1`<br />
`##Item 2.2`

## Pre-Formatted Text
`-/Text/-`

## Strike
`--Text--`

## Table
`||Row 1, Column 1|Row 1, Column 2`<br />
`Row 2, Column 1| Row 2, Column 2||`

## Title Bar
`-=Text=-`

## Underscore
`===Text===`

## Variable
`%VarName%`

# Plugins
Plugins are where the real power comes through in wikiLingo, they are a playground where JavaScript, CSS, HTML, and true raw programming meet.  They can be used to do simple things like style text, or complex things, like server side or client side events.
## Inline Plugin
`{plugin parameter1="value" parameter2="value"}`

## Standard Plugin
`{PLUGIN(parameter1="value" parameter2="value")}`<br />
`...plugin body`<br />
`{PLUGIN}`

## Plugin Example
`{TABS()}`<br />
&nbsp;&nbsp;`{TAB(title="Tab 1 Title")}`<br />
&nbsp;&nbsp;&nbsp;&nbsp;`I'm the content in tab 1 ;).`<br />
&nbsp;&nbsp;`{TAB}`<br />
&nbsp;&nbsp;`{TAB(title="Tab 2 Title")}`<br />
&nbsp;&nbsp;&nbsp;&nbsp;`I'm the content in tab 2 :P.`<br />
&nbsp;&nbsp;`{TAB}`<br />
`{TABS}`

# Html
In wikiLingo, HTML is a first class language that can exist right along side standard expressions.  HTML such as **applet, iframe, link, scripts, & style are turned off** by default to ensure platform safety (but these can easily be turned on using events and configurations).