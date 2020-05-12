# JSLIB Commands
**Updated as of: 2/19/2020**

This page will describe the functionality of each available command in the JS lib built so far. The page is under construction and as new commands are created they will be documented here. Each command is meant to be placed into the question text of a question.

***

## Table of contents

<details><summary>Click to view</summary>
<p>

* [runDD](#001-runDD)
* [excludeDD](#002-excludeDD)
* [pauseDD](#003-pauseDD)
* [stopDD](#004-stopDD)
* [rot](#005-rot)
* [rotul](#006-rotul)
* [EnablingTextFiltering](#007-Enabling-Text-filtering)
* [e-t](#008-e-t)
* [e-o](#009-e-o)
* [t-o](#010-t-o)
* [p-o](#011-p-o)
* [ansFlip](#012-ansFlip)
* [ansInsWord](#013-ansInsWord)
* [RotationTracking](#014-RotationTracking)

</p>
</details>

***
### 001 `runDD`

Marks the survey to had DD ran for it from this question onward. Currently supports: Radio, Array, Free Text, Other options. 

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<runDD></runDD>`

**Explanation:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Enables DD for the rest of the survey. Just have these tags in the question body of any survey.
it's recommended that you place this in the first question for trimode, and the welcome text for single mode. If DD tags are present
in the survey's question text, a red warning will appear with the rest of the warnings telling you!


[Back to table of contents](#table-of-contents)

***
### 002 `excludeDD`

Used to have runDD avoid certain answer options in radio questions.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<excludeDD>Q1,1|Q2,3,4,5|Q3,99</excludeDD>`

**Explanation:**\
Don't select options 1 for Q1. Don't select options 3, 4, 5 for Q2, and don't select option 99 for Q3


[Back to table of contents](#table-of-contents)
***

### 003 `pauseDD`

If the runDD command was executed, then stops DD for this question only. DD will continue as normal after this question.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<pauseDD></pauseDD>`

**Explanation:**\
Stops DD for only this question. The cookie is left intact, so after the current question, DD will continue.

[Back to table of contents](#table-of-contents)
***

### 004 `stopDD`

Stops running DD for the rest of the survey and this question inclusive. If the runDD command wasn't executed, it does nothing.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<stopDD></stopDD>`

**Explanation:**\
Stops DD for the rest of the survey. The cookie responsible for running DD is cleared.

[Back to table of contents](#table-of-contents)
***

### 005 `rot`

Rotates inline text and if specified, answer options as well.

**Example simple rotation:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<rot>item1, |item2,|item3,</rot> which do you prefer?`

The OR/pipe symbol "|" is used to separate the rotating options. Here `item1, `, `item2,` and `item3,` will rotate in random order.

**Example anchored option:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<rot>item1, |item2, |$$ or |item3,</rot> which do you prefer?`

If the double dollar sign `$$` prefixes a rotating item, that item will not rotate from it's position. This Anchors the option. The ` or ` statement in the example will not rotate from it's position.

**Example rotating answer options with text:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<rot>item1, [0]|item2, [1]|$$ or |item3,[2, 3]</rot> which do you prefer?`

When comma delimited numbers are surrounded in square brackets, it assigns those answer option indices to that text. So for example, when `item1` moves, the answer option at index 0 will move along with it.
In the case of `item3`, answer options 2 and 3 will both rotate in the order the text rotates.

**Example matching rotation:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<rot id="example1">item1,|item2, |$$ or |item3,</rot> matches order of <rot id="example1">test1| test2|$$ or |test3</rot>`

To have two rotating elements match rotation, simply give them the same HTML ID. Here both rotations contain the id `example1`.
The first one to rotate will pass it's rotation order to the second one, so they both rotate in the same order. Rotations with the same ID will rotate
across pages. This means, the same id can be used across multiple questions to have them match rotation order.


[Back to table of contents](#table-of-contents)
***

### 006 `rotul`

This functions identically to `<rot>`. The difference is that this will make an HTML list, where as rot was inline rotation.
Any anchored options of spaces will not create a new list element, and will instead be ignored.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<rotul>test1 | test 2 | test 3</rotul>`

**Explanation:**\
This will rotate `test 1` and `test 2` and `test 3` in a random order. The resulting reorder will be displayed as a `<ul>` element.


[Back to table of contents](#table-of-contents)
***


### 007 `Enabling Text filtering`

The previous commands filter text, however, they require a little bit of setup. On the first question to appear
on the survey, you must include the following script:
```javascript
<script>
    SetpMode('{pMode}');
    ParseModeText();
</script>
```
This is only required ONCE and on the first question. It will set the pMode for the tags to start using, and
the second line allows you use the tags in the same question you have this script.


[Back to table of contents](#table-of-contents)
***


### 008 `e-t`

Email and Texting only. Text or data surrounded by this tag will only be shown when pMode is email(2)/texting(3).
These HTML tags are meant to be used inside question body, and answer option **text**. They are not a replacement for 
relevance equations or equation text for example. Only displayed text.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<e-t>My email/Text only content<br>I can do this</e-t>`

[Back to table of contents](#table-of-contents)
***

### 009 `e-o`

Email Only. Text or data surrounded by this tag will only be shown when pMode is Email (2).
These HTML tags are meant to be used inside question body, and answer option **text**. They are not a replacement for 
relevance equations or equation text for example. Only displayed text.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<e-o>My email only text<br>I can do this</e-o>`

[Back to table of contents](#table-of-contents)
***

### 010 `t-o`

Text only. Text or data surrounded by this tag will only be shown when pMode is Text (3).
These HTML tags are meant to be used inside question body, and answer option **text**. They are not a replacement for 
relevance equations or equation text for example. Only displayed text.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<t-o>My Text only text<br>I can do this</t-o>`

[Back to table of contents](#table-of-contents)
***

### 011 `p-o`

Phone only. Text or data surrounded by this tag will only be shown when pMode is Phone (1).
These HTML tags are meant to be used inside question body, and answer option **text**. They are not a replacement for 
relevance equations or equation text for example. Only displayed text.

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<p-o>My email only text<br>I can do this</p-o>`

[Back to table of contents](#table-of-contents)
***

### 012 `ansFlip`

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

### 013 `ansInsWord`
**Arguments:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*string* word
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*number* index

Inserts a word into the answer options after a given index. S

**Example:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<ansInsWord>OR, 2</ansInsWord>`

Inserts the word, "OR" after the answer option at index 2. It will look like "A B C OR D" if there are 4 answer options.

[Back to table of contents](#table-of-contents)
***

### 014 `RotationTracking`

To set up Rotation tracking for a survey there are two steps. 
Step 1) As the last question of the survey, make a short free text. It's question text is:
```javascript
<script>
$(document).ready(function() {
    $('#question{QID}').hide();
    $('#movenextbtn').hide();
    $('#question{QID} input[type="text"]').val(Cookies.get('rotationTracker'));
	Cookies.remove('rotationTracker');
    $('#movenextbtn, #movesubmitbtn').trigger('click');
  });
</script>
```
Step 2) In the first question of the survey, include this script:
```javascript
<script>
    StartRotationTracker()
</script>
```
With this setup, when you look at responses on a completed survey, the shortfree text will include
the rotations for the whole survey.

[Back to table of contents](#table-of-contents)
***

