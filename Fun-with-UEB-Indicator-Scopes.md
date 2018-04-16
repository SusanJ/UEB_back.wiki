Indicators are the braille equivalent of markup. UEB has more than 50 indicators which.  Many of these comes in sets of four: three start indicators and one terminator. The three start indicators in a set have different scopes. The symbol version applies only to the next symbol; the word or sequence version applies only to the next item; the passage version applies to several, usually at least three, words or sequences.  The three start indicators also have different means of being terminated. The symbol one is always terminated implicitly after its immediately following braille symbol. The word one is terminated several different ways depending on the situation. It is often terminated implicitly by the end of the word or by other context specific to the type of indicator but can also be terminated explicitly by the terminator when required. The passage one is always terminated explicitly by the terminator.

This implementation of indicators differs from what is used in XML-based markup languages. XML markup tags come in sets of two: a start tag and a matching end tag by which it is always terminated independently of the number of characters in the run of text affected by the markup.

The use of indicators in UEB amd other braille systems is essential  to compensate for the small number of braille cells in contrast to the large number of print characters in even simple print documents. Umderstanding and using braille indicators is too big a subject to cover in a short article.  As the ttile suggests, the focus of this article is indicator scoping. The  braille indicators to represent different print typeforms make a good introduction to those topic because thier scoping rules are similar  to those of other braille indicators but, unlike other braille indicators including the numeric indicator, they have print analogues that shoud make examples easier to understand.

[Although this Wiki is intended primarily for persons familiar with braille it is probably worth pointing out that braille typeform indicators aren't for instructing an application how to render braille source as, for example, the way markup in HTML source instructs a browser. This is because the nature of tactile reading necessitates consistency in the rendering of the braille cells. In other words, any typeform (or other) indicator symbols are a simply part of the braille text to be interpreted by the braille reader. This of course adds clutter which is minimized to the extent possible by the different versions of an indicator that depend on scope.

On a related note, I've been asked by persons unfamiliar with braille why bother with typeform markup if it doesn't affect the appearance of the braille.  There are of course many answers.  One is that special typeforms sometimes have a semantic purpose. Another is that there are various reasons why a braille user might want a facsimile transcription of a print document.]

The differencs between the use of XML-style  markup and UEB indicators is  illustrated in the following examples of bold typeform markup. The first four examples show HTML-like source followed a typical rendering.


(1) `A <b>v</b>ery nice day.`  would be rendered as: A <b>v</b>ery nice day.

(2) `A <b>ve</b>ry nice day.`  would be rendered as: A <b>ve</b>ry nice day.

(3) `A <b>very</b> nice day.`  would be rendered as: A <b>very</b> nice day.

(4) `A <b>very nice day.</b>`  would be rendered as: A <b>very nice day.</b>

  Here the same four examples are shown in pseudo-uncontracted braille where the letters SS, WW, PP, and TT  represent the Symbol, Word, Pattern and Terminator braille indicators respectively. (Most braille indicator symbols use several braille cells; the UEB bold typeform symbol indicators each use two braille cells.)

(1) `A SSvery nice day.` 

(2) `A WWveTTry nice day.`  

(3) `A WWvery nice day.` 

(4) `A PPvery nice day.TT` 

The use of different versions depending on the scope of a braille indicator adds to the difficulty of automating the translation of print to braille and also of automating the backtranslation of braille to print although the biggest difficulty is taking into account the impact of braille indicators that don't have print analogues.

Even typeform indicators present problems. When  translating print source marked up with typeform tags to braille the print markup tags can't simply be translated to the corresponding braille symbols because
their scopes have to be taken into account in order to determine the correct version of the corresponding braille start symbol and whether or not an explicit termination indicator is required. 

During backtranslation any typeform start and termination indicators can of course be easily replaced with the corresponding markup specified by the particular format of the electronic print output.  However, it isn't as straightforward to devise and implement an algorithm for determining where to insert explicit print terminating markup in those cases where the braille start indicators have implicit scopes. 


 