Welcome to the 🔍 ugrep wiki!

This is an incredibly fun project to work on, to explore new search algorithms and ideas.

## What does the initial U stand for in ugrep?

U name it. The U wasn’t used by any other grep tools I could find, so “ugrep” was a logical choice. But if you really must, take a pick:

- User friendly grep (yes it is, but that's not the only goal)
- Universal grep (yes, it supports features of competing greps, but sounds too grandiose)
- Ultra grep (too extreme)
- Uberty grep (too plenty, too über)
- Unzymotic grep (too fab)
- u grep (just about right)

## Why is ugrep fast, aren't all grep just as fast?

There is a lot of BS (pardon me) written on how and why a certain grep tool is or is not fast. It depends. The simple answer is that the latest CPU generations made many of the classic string matching algorithms obsolete. Exploiting modern CPU hardware gives a relatively easy performance gain, i.e. combining the power of SIMD and multi-threading. However, ugrep uses new methods from our research lab to avoid costly CPU branching (branches that are hard to predict by the CPU's branch predictor), in favor of using specialized logic and arithmetic hashing techniques to predict matches before attempting a more expensive regex pattern match. When a possible match is predicted, a pattern match is performed with [RE/flex](https://github.com/Genivia/RE-flex). This DFA-based regex library is much faster than other libraries such as PCRE2, even when PCRE2's JIT is enabled. Also, worker threads are optimally load balanced with "lock-free job stealing" and asynchronous IO to minimize overhead.

## Is ugrep reliable and stable?

Over 1000 test cases are evaluated when you install ugrep. We at our lab (and many others) use, test, and evaluate ugrep regularly. It also meets the highest quality standards (A+) for C++ source code according to [lgtm](https://lgtm.com/projects/g/Genivia/ugrep/context:cpp).

## What's new?

It's fast but also offers more user-friendly features than other grep tools. It's not just trivial stuff such as _"I like it because it has a short name and smarter defaults such as colors and recursion"_ as some people claim about their favorite choice of xyzgrep. Duh... those folks probably never heard of shell aliases to default-enable options they like.

Seriously, here are a few  examples of what's new.

Option `-Q` opens a *query UI* to search files and select results to output:
<br>
![](https://www.genivia.com/images/scranim.gif)
<br>
<br>
Option `-t` searches files by *file type* and *predefined source code search patterns* can be specified with option `-f`:
<br>
<img src="https://www.genivia.com/images/scr1.png" width="570" alt="">
<br>
<br>
Option `-z` searches *archives* (cpio, pax, tar, zip) and *compressed files* (zip, gz, bz2, xz, lzma, Z):
<br>
<img src="https://www.genivia.com/images/scr2.png" width="570" alt="">
<br>
<br>
Options `-U`, `-W` and `-X` search *binary files*, displayed as *hexdumps*:
<br>
<img src="https://www.genivia.com/images/scr3.png" width="570" alt="">
<br>
<br>
Option `--filter` searches *pdf and office documents*:
<br>
<img src="https://www.genivia.com/images/scr4.png" width="570" alt="">

## Is ugrep evolving?

Yes. Its speed will continue to improve and features will be added. I have ideas to add new stuff.

## Where can I find the tutorial, documentation, and examples?

It's all in one [README](https://github.com/Genivia/ugrep#table-of-contents) on GitHub.

## Can I help?

Absolutely! There are many ways to contribute. I may also post information on work in progress. Me or someone in the team may ask for help now and then. So check it out or contact me directly.

-- Robert