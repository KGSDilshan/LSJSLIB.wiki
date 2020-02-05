# JSLIB Commands
**Updated as of: 2/4/2020**

This page will describe the functionality of each available command in the JS lib built so far. The page is under construction and as new commands are created they will be documented here. Each command is meant to be placed into the question text of a question.

***

## Table of contents

<details><summary>Click to view</summary>
<p>

* [runDD](#001-runDD)
* [pauseDD](#002-pauseDD)
* [stopDD](#003-stopDD)
* [rot](#004-rot)
* [rotul](#005-rotul)
* [e-t](#006-e-t)
* [p-o](#007-p-o)
* [ansFlip](#008-ansFlip)
* [ansInsWord](#009-ansInsWord)

</p>
</details>

***
### 001 `runDD`

Marks the survey to had DD ran for it from this question onward. Currently supports: Radio, Array, Free Text, Other options. 

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<runDD></runDD>`

[Back to table of contents](#table-of-contents)
***

### 002 `pauseDD`

If the runDD command was executed, then stops DD for this question only. DD will continue as normal after this question.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<pauseDD></pauseDD>`

[Back to table of contents](#table-of-contents)
***

### 003 `stopDD`

Stops running DD for the rest of the survey and this question inclusive. If the runDD command wasn't executed, it does nothing.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<stopDD></stopDD>`

[Back to table of contents](#table-of-contents)
***

### 004 `rot`

Rotates inline text and if specified, answer options as well.

**Example simple rotation:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<rot>item1, |item2,|item3,</rot> which do you prefer?`

The pipe symbol "|" is used to separate the rotating options. Here item1, item2 and item3 with rotate in random order.

**Example anchored option:**\

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<rot>item1, |item2, |$$ or |item3,</rot> which do you prefer?`

The double dollar sign "$$" is used to signify when an option is anchored. The "or" statement here will not rotate from it's position.

**Example rotating answer options with text:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<rot>item1, [0]|item2, [1]|$$ or |item3,[2, 3]</rot> which do you prefer?`

When numbers are surrounded in square brackets, it assigns those answer option indices to that text. This way, when item1 moves for example, answer option at index 0 will move along with it.

**Example matching rotation:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<rot id="example1">item1,|item2, |$$ or |item3,</rot> matches order of <rot id="example1">test1| test2|$$ or |test3</rot>`

To have two rotating elements match rotation, simply give them the said HTML ID. Here both rotations contain the id `example1`.

[Back to table of contents](#table-of-contents)
***

### 005 `rotul`

This functions identically to `<rot>`. The difference is that this will make a list, where as rot was inline rotation.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<rotul>test1 | test 2 | test 3</rotul>`

[Back to table of contents](#table-of-contents)
***

### 006 `e-t`

Email and Texting only. Text or data surrounded by this tag will only be shown when pMode is email(2)/texting(3).

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<e-t>My email only text<br>I can do this</e-t>`

[Back to table of contents](#table-of-contents)
***

### 007 `p-o`

Phone only. Text or data surrounded by this tag will only be shown when pMode is Phone (1).

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<e-t>My email only text<br>I can do this</e-t>`

[Back to table of contents](#table-of-contents)
***

### 008 `ansFlip`

**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*number* first index
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*number* last index

Flips or mirrors answer options from a given starting index to an ending index inclusive.
That is, if first index is 0 and last index is 5, answer options 0, 1, 2, 3, 4, 5 will all randomly have a chance to be flipped. That is, A B C D E F -> F E D C B A

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<ansFlip data-ans="1, 4"></ansFlip`

Flips answer options from index 1 to index 4.

[Back to table of contents](#table-of-contents)
***

### 009 `ansInsWord`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*string* word
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*number* index

Inserts a word into the answer options after a given index. S

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<ansInsWord>OR, 2</ansInsWord>`

Inserts the word, "OR" after the answer option at index 2. It will look like "A B C OR D" if there are 4 answer options.

[Back to table of contents](#table-of-contents)
***
