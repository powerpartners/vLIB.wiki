This tag includes a template directly into the current template at the point where the tag is found. The included template contents are used exactly as if its contents were physically included in the master template.
(it acts more as a php-style require than an include)

```
<TMPL_INCLUDE FILE="index.tmpl">
```
or
```
<TMPL_INCLUDE NAME="index.tmpl">
```

The file specified can be a full path - beginning with a '/'. If it isn't a full path, the path to the enclosing file is tried first. After that each of the 'additional' paths set in OPTIONS are tried. After that the OPTION 'TEMPLATE_DIR' is tried next, if it exists. Next, the relative path from the php script is consulted. As a final attempt, vlibTemplate tries from the directory where vlibTemplate is installed.

There are 2 available modes of including: `PRECOMPILED` and `INLINE`. It can be controlled by `MODE` attribute of the tag or by global `OPTIONS['INCLUDE_MODE']`.

```
<TMPL_INCLUDE FILE='item.tmpl' MODE="INLINE">
```

In `PRECOMPILED` mode (default) file(s) to include are compiling before being included in parent template. In this mode there are no ability to use loop vars inside included files, but there is protection against infinitly recursive includes. An arbitary limit of 10 levels deep is imposed. You can alter this limit with the `OPTIONS['MAX_INCLUDES']`. See the entry for this option below for more details.

In `INLINE` mode including files includes as inline. So you can use constructions like this:
> index.tmpl
```
<h2>First loop</h2>
<table>
  <TMPL_LOOP NAME='data_1'>
    <TMPL_INCLUDE FILE='item.tmpl' MODE="INLINE">
  </TMPL_LOOP>
</table>

<h2>Second loop</h2>
<table>
  <TMPL_LOOP NAME='data_2'>
    <TMPL_INCLUDE FILE='item.tmpl' MODE="INLINE">
  </TMPL_LOOP>
</table>
```
> item.tmpl
```
  <tr>
    <td><TMPL_VAR NAME="date"></td>
    <td><TMPL_VAR NAME="name"></td>
    <td><TMPL_VAR NAME="status"></td>
  </tr>
```

But be warned that `INLINE` mode has no recursion control!