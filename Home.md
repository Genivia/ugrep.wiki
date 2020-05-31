Welcome to the 🔍 ugrep wiki!

## Why is ugrep fast, aren't all grep just as fast?

Yes, ugrep is typically faster than other grep for common search patterns. See [speed comparisons](https://github.com/Genivia/ugrep#speed). Ugrep uses new methods from our research lab. For example to avoid costly CPU branching (branches that are hard to predict by the CPU's branch predictor) in favor of using specialized logic and arithmetic hashing techniques to predict matches before attempting a more expensive regex pattern match. When a possible match is predicted, a pattern match is performed with [RE/flex](https://github.com/Genivia/RE-flex). This DFA-based regex library is much faster than other libraries such as PCRE2, even when PCRE2's JIT is enabled. Also, ugrep's worker threads are optimally load balanced with "lock-free job stealing" and by utilizing efficient non-blocking/buffered asynchronous IO to avoid synchronization latencies.

## Why did you build ugrep?

We were looking for a grep tool to quickly dig trough hundreds of zip- and tar-archived project repos with thousands of source code files, documentation files, images, and binary files. We wanted to do this without having to expand the archives, to save time and storage resources. With ugrep we have the ability to specifically search source code (with option `-t`) while ignoring everything else in these huge zip- and tar-archives. Even better, ugrep can ignore matches in strings and comments in source code using "negative patterns", e.g. with `-f c++/zap_strings -f c++/zap_comments`.

## Is ugrep mature and stable?

Over 1000 test cases are evaluated when you install ugrep. We at our lab (and many others) use, test, and evaluate ugrep regularly and we cannot accept errors. The [RE/flex library](https://github.com/Genivia/RE-flex)  used by ugrep for pattern matching has been around for several years. Ugrep also meets the highest quality standards (A+) for C++ source code according to [lgtm](https://lgtm.com/projects/g/Genivia/ugrep/context:cpp).

## What's new?

It's fast but also offers more user-friendly features than other grep tools. It's not just trivial stuff such as improved defaults: recursive search when no files are specified, search directories specified on the command line, colorize output, and if desired, ignore hidden files and enable a pager by default when installing ugrep with `./build.sh`.

Seriously, here are a few examples of what's new.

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
<br>
<br>
Option `-Z` searches for *fuzzy (approximate) matches* within an optionally specified max error:
<br>
<img src="https://www.genivia.com/images/scr5.png" width="570" alt="">

## Is ugrep evolving?

Yes. Its speed will continue to improve and features will be added. I have ideas to add new stuff.

## Where can I find the tutorial, documentation, and examples?

It's all in one huge [README](https://github.com/Genivia/ugrep#table-of-contents) on GitHub.

## What does the initial U stand for in ugrep?

U name it. The U wasn’t used by any other grep tools I could find, so “ugrep” was a logical choice. But if you really must, take a pick:

- User friendly grep (yes it is, but that's not the only goal)
- Universal grep (yes, it supports features of competing greps, but what does Universal mean?)
- Ultra grep (yes it is ultra fast, but ultra ... what? Extreme what?)
- Uberty grep (sounds too über...)
- Unzymotic grep (too fab...)
- u grep (just about right!)

## Can I help?

Absolutely! There are many ways to contribute. Ideas can be posted as issues. Me or someone in the team may ask for help now and then.

**If you like ugrep and use it, even occasionally, please ⭐️ the project**

-- Robert