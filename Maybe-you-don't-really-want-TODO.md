## Why do I need keywords?

If, while writing the code, an idea came to your mind that may help you in further work with it, you should leave a comment. Keywords allow you to classify comments and speed up the search.

## I use TODO, why do I need others?

Since the purpose of keywords is to classify comments, using a larger dictionary will expand the number of groups into which they are divided. In addition, you can set up processing of different groups in CI.

## What are the keywords?

Different languages and standards are adopted, but here is a list of the most common and what they mean:

* `NOTE` - the code works without problems but the algorithm looks too complicated to understand.
* `HACK` - the code works but is written dirty and can potentially cause problems. It is usually used as `HACK: FIXME: `.
* `FIXME` - the code generally works and covers some cases but there are serious doubts about its functionality. Usually it occurs when the code is written in a hurry with the expectation of further rewriting.
* `BUG` - the code contains an error, perhaps unpredictable behavior.
* `STOPSHIP` - the code contains a critical error or does not work at all. It must be corrected before getting into production. `STOPSHIP: FIXME: ` or `STOPSHIP: BUG: ` should be used.
* `TODO` - no problem, but some part should be finished. Usually happens if something is missing.

## Okay, how do I write a comment?

### Concentrated

The comment should be written on a separate line and be a short, complete sentence. If you need more than one line for description, you should put the main idea in the first line. This will simplify further search and accelerate understanding.

If you have any additions, write them on the next lines.

|Yes |No |
|---|---|
|**STOPSHIP**: **FIXME**: The server may explode from the load |**NOTE**: The server may explode from the load |
|**TODO**: The algorithm can be accelerated |**STOPSHIP**: **TODO**: The algorithm can be accelerated |

### Clean

Usually such comments are written on a separate line, with a space after the comment starts and a colon after the keyword. And UPPERCASE, of course.

```js
// NOTE: That code is awesome
```
