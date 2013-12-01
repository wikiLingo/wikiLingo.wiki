## wikiLingo splits up parsing into stages:
* Lexical analysis finds tokens within a string
* when certain sets of tokens are detected (which is a "syntax") they can then be parsed
* once a syntax can be parsed, it is set as an expression
* these expression are assembled together as a hierarchy, this is the "Object Model" or OM
* after the OM has been completely assembled, it can be rendered to whatever output the expression permits.

Imagine:
string -> lex -> tokens -> syntax -> parse -> expression -> render

## Why so many stages?
If you break up how parsing is done in your mind, these are some of the natural steps.  Lets say we want to parse the following string (the string 'text' set to bold): {{{__text__}}}
* {{{"__text__"}}} is sent to wikiLingo to be processed
* {{{"__"}}} is detected as a bold token, which starts the bold state
* {{{"text"}}} is detected as content
* {{{"__"}}} is detected as a bold token, we now have an entire syntax, we can now stop the bold state
* The parser sets what has been parsed to an expression of type "Bold"
* We can now render the expression as {{{"<strong>text</strong>"}}}

Alternately we can render the expression with different attributes depending on what we want to do with it.  For example, if we want to use a wysiwyg editor, rather than a standard text editor, so the the end user doesn't have to learn  that {{{"__"}}} starts bold and {{{"__"}}} ends it, we can use the WikiLingoWYSIWYG parser, which changes the output to the following: {{{"<strong data-element='true' data-type='WikiLingo\Expression\Bold'>text</strong>"}}}.
Bold may be an overly simply example, because there are more difficult concepts, like lists (which are essentially just a façade for a hierarchy), or plugins, which is where the real power of wikiLingo shines.

## Wait a minute, wysiwyg?
Yup, that is what I said.

## How does wysiwyg work in wikiLingo?
I can assure you first it is not magic.  There are no mirrors or smoke, in the example of the above wikiLingo knows the difference between wikiLingo markup, and standard html.  Consider the difference in expression when using the wysiwyg parser with a simple example.  Lets say a user has entered some html in their either the source editor or wysiwyg editor of the following:
{{{
"<strong>text</strong>
__text__"
}}}

With just wikiLingo this becomes:
{{{
"<strong>text</strong>
__text__"
}}}

With WikiLingoWYSIWYG this becomes: 
{{{
"<strong>text</strong>
<strong data-element='true' data-type='WikiLingo\Expression\Bold'>text</strong>"
}}}
WikiLingoWYSIWYG turns wikiLingo output to be used with a WYSIWYG editor (think wikiLingo to WYSIWYG)
WikiLingoWYSIWYG is intended to be used with it's opposite, called WYSIWYGWikiLingo (think WYSIWYG to wikiLingo).  If you feed the output of WikiLingoWYSIWYG to WYSIWYGWikiLingo, the following syntax will be generated:
{{{
"<strong>text</strong>
__text__"
}}}

So wikiLingo has in-fact, 3 main parser types
* WikiLingo, wikiLingo markup in, standard html out
* WikiLingoWYSIWYG, wikiLingo markup in, wysiwyg and html out
* WYSIWYGWikiLingo, wysiwyg and html in, wikiLingo markup out

This allows us to maintain a markup, and visually present it as well to someone so that they don't have to actually learn the markup.