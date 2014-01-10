**No.**

_"But that is what it looks like!"_ you say...

## Why is it different?
wikiLingo is a platform, an architecture for designing and programming, sort of like a whiteboard.  But it is more.  I will get into that more in a minute, but first let me explain the wysiwyg approach used in wikiLingo.

## The WYSIWYG approach in wikiLing
_Every modern web browser has a built in wysiwyg editor._  This editor can be used to modify areas within a webpage.  However, not all modern web browser's wysiwyg editor perform the same or act the same.  So wikiLingo uses (for the time being) **medium.js** to help the browser's wysiwyg editor act very similar.  So **wikiLingo does not contain a wysiwyg editor**, instead, we unleash the power of your web browser with a small amount of javascript.

## But why not use a standard WYSIWYG editor?
The more the web moves forward, the more similarly these browsers are behaving.  Eventually they will not need a monolithic wysiwyg project, so why go down the path that will eventually end?  At the time of writing medium.js is not very mature, and neither is the wysiwyg component in wikiLingo, HOWEVER, the data transformation works very very well.  As more projects start to use wikiLingo, it will mature.  But it already is a robust platform for designing, styling, and programming.

## How, then, is wikiLingo more than a WYSIWYG editor?
wikiLingo has several core concepts:
* Simple Expressions (Bold, Center, Code, Color, Headers, Italic, Line, Strike, Html, Title Bar, Underscore)
* Advanced Expressions (Comment, Description List, FutureLink-Protocol Link, No Parse, Pre-Formatted Text, Table, Variable, Wiki Link, Wiki Link Type, Wiki Unlink, Word Link)
* Plugins (hint: this is the real power)

## You still haven't answered the question!
Wow, you are sharp.  By using the above expressions, wikiLingo becomes more than a wysiwyg, it becomes an IDE (an integrated development environment) for the web.  By using the "expressions" together, content is JIT (just in time) processed.  Consider the power that a developer has with an IDE.  A developer can manipulate content, build reports, communicate, create 3d architectures.  But what if the developer didn't know he was developing?

## An IDE that can be tailored to an environment
Many people know the power of spreadsheets, right?  You can add numbers, project sales, use logarithm to know how much you'll end up paying on your mortgage, or even manage stocks and bonds.  Most people don't think about it, but the spreadsheet is a type of IDE, and the language is very simple, it looks like this: "=SUM(A1)" .  Most people don't think of a spreadsheet as an IDE, or of themselves as developers.  But if you've used a spreadsheet it is, and you are.  The reason?  The IDE has been tailored to that environment.  With wikiLingo you could do something similar, give user's that type of power.  Let anyone develop.

## But how is making something bold programming?
It isn't, the concept I'm referring in wikiLingo is that of plugins.  These plugins are pretty simple, and look like this if you are viewing wikiLingo Source: "{PLUGIN_NAME_HERE()} Plugin Body {PLUGIN_NAME_HERE}".  A plugin can be very simple, event outputting something very simple, like bold text, or something more complex.

## What sort of power do I gain by using wikiLingo Plugins?
Plugins can also use Parameters, either direct values or Variables: "{PLUGIN_NANE_HERE(parameter1='direct value' parameter2='{{Variable}}')} Plugin Body {PLUGIN_NAME_HERE}"
These parameters can be used with permissions, so that the Plugin Body is only sent to those who need to see it.  Plugins can be styled with any valid css attribute using parameters.  Plugins can be used inside of other plugins (as well as any type of expression above), there is no nesting limit or content limitation.  The "power" of wikiLingo is really up to you, what do you want to create with it? ;)