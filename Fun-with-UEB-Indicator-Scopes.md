Indicators are the braille equivalent of markup. UEB has more than 50 indicators which.  Many of these comes in sets of four: three start indicators and one terminator. The three start indicators in a set have different scopes. The symbol version applies only to the next symbol; the word or sequence version applies only to the next item; the passage version applies to several, usually at least three, words or sequences.  The three start indicators also have different means of being terminated. The symbol one is always terminated implicitly after its immediately following braille symbol. The word one is terminated several different ways depending on the situation. It is often terminated implicitly by the end of the word or by other context specific to the type of indicator but can also be terminated explicitly by the terminator when required. The passage one is always terminated explicitly by the terminator.

This implementation of indicators differs from what is used in XML-based markup languages. XML markup tags come in sets of two: a start tag and a matching end tag by which it is always terminated independently of the number of characters in the run of text affected by the markup.

[Although this Wiki is intended primarily for persons familiar with braille it is probably worth pointing out that braille indicators aren't used to instruct an application how to render braille source as, for example, the way markup in HTML source instructs a browser. Since the nature tactile reading necessitates uniformity in the rendering of characters, any markup symbols are a simply part of the braille text to be interpreted by the braille reader. This of course adds clutter which is minimized to the extent possible by the different versions of an indicator that depend on scope..]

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
 