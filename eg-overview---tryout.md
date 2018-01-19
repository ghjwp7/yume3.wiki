<html>
<!-- $Id: eg-overview.html $ -->
<head>
<title>yume3 (yume) screen shots examples
</title>
<meta name="keywords" content="yume, yume2, custom, menu, examples">
</head>

<body>
<A name=top>
<h1>Screen shots for <a href=../>yume3 (yume)</a> easy custom menus program</h1>

<UL>
<hr><LI><A name=abc-def-ghi>
<h3>abc-def-ghi : Redirection example</h3></A>
<img src=eg-ss-10.jpg>
![eg-ss-10.jpg](http://yume3.sourceforge.net/yume3/web/eg-ss-10.jpg)
<br>Link to <a href="../examples/abc-def-ghi">code</a>
<br><strong>abc-def-ghi</strong> contains a yume command of the form "yume ... > t",
which causes standard output from yume and its abc and def
subprocesses to be directed into file t.  (Standard output from ghi is
directed into file u.)  abc, def, and ghi are shell scripts with
commands like "<code>echo This is def at `date`</code>".  Each time abc or def
executes, the output is appended to file t.  File t can be displayed
(on the console where abc-def-ghi was started) via the "cat t to
stderr" button.  Each time ghi executes, the output overwrites file
u.  File u can be displayed via the "cat u to stderr" button.
<br><hr><A href=#>Return to top</a>
</LI>
<!--end of list of examples-->
</UL> 
