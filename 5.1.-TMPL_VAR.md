The `<TMPL_VAR>` tag is very simple. For each `<TMPL_VAR>` tag in the template you call `$tmpl->setvar('VARNAME', "VALUE")`.

When the template is output the `<TMPL_VAR>` is replaced with the VALUE text you specified.

Optionally there are 2 more attributes that you can add to this tag:

1. `Escape` .. value may be:
    1. `html` -> html escapes the variable, i.e. exchanging '<' with '\&lt;' , '>' with '\&gt;' and '&' with '\&amp;'.
    2. `url` -> url escpaes the string, i.e. exchanging ' ' with '+' and '/' with '%2F'.
    3. `sq` -> escapes single quotes within a string, i.e. "I can't" becomes "I can\\'t".
    4. `dq` -> escapes doubles quotes within a string, i.e. 'she said: "Hello!".' becomes 'she said: \\"Hello!\\".'
    5. `none` -> turns off any escaping for this particular variable.
2. `Format` .. value may be:
    1. `strtoupper` -> transforms var to upper case.
    2. `uc` -> same as strtoupper (upper case).
    3. `strtolower` -> transforms var to lower case.
    4. `lc` -> same as strtolower (lower case).
    5. `ucfirst` -> makes the first character of the var uppercase.
    6. `lcucfirst` -> first transforms the var to lower case, then does a ucfirst on it.
    7. `ucwords` -> makes the first character of every word in the var upper case.
    8. `lcucwords` -> first transforms var to lower case, then does a ucwords on it.

Both of these tags may have extra elements added at any time. If in the future you need something added, then visit vLIB support and if we think it's feasable, we'll add it.

Here's an example of a complete tag:
```
   My e-mail is: <TMPL_VAR NAME='email' escape='html' format='lc'>.
```
