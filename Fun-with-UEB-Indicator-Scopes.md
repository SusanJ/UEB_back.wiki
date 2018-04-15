Indicators are the braille equivalent of markup. UEB has more than 50 indicators which.  Many of these comes in sets of four: three start indicators and one terminator. The three start indicators in a set have different scopes. The symbol version applies only to the next symbol; the word or sequence version applies only to the next item; the passage version applies to several, usually at least three, words or sequences.  The three start indicators also have different means of being terminated. The symbol one is always terminated implicitly after its immediately following braille symbol. The word one is terminated several different ways depending on the situation. It is often terminated implicitly by the end of the word or by other context specific to the type of indicator but can also be terminated explicitly by the terminator when required. The passage one is always terminated explicitly by the terminator.

This implementation of indicators differs from what is used in XML-based markup languages. XML markup tags come in sets of two: a start tag and a matching end tag by which it is always terminated independently of the number of characters in the run of text affected by the markup.

[Although this Wiki is intended primarily for persons familiar with braille it is probably worth pointing out that braille indicators aren't used to instruct an application how to render braille source as, for example, the way markup in HTML source instructs a browser. The markup symbols are a simply part of the braille text to be interpreted by the braille reader which of course adds clutter. The different versions of an indicator are intended to minimize clutter.]

The differencs between the use of XML-style  markup and UEB indicators is  illustrated in the following examples of bold typeform markup. The first four examples show HTML-like source followed by how it would typically be rendered.


(1) `A <b>v</b>ery nice day.`  would be rendered as: A <b>v</b>ery nice day.

(2) `A <b>ve</b>ry nice day.`  would be rendered as: A <b>ve</b>ry nice day.

(3) `A <b>very</b> nice day.`  would be rendered as: A <b>very</b> nice day.

(4) `A <b>very nice day.</b>`  would be rendered as: A <b>very nice day.</b>

  The uncontracted braille analog would be similar to what is shown below where the letters S, W, P, and T have been used to represent the braille indicators.

(1) `A Svery nice day.` 

(2) `A WveTry nice day.`  

(3) `A W>very nice day.` 

(4) `A Pvery nice day.T` 
 