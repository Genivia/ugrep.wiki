Welcome to the ugrep wiki!

## What does the initial U stand for in ugrep?

U name it. The U wasn’t used by any other grep tools I could find, so “ugrep” was a logical choice. But if you really must, take a pick:

- User friendly grep (too subjective)
- Universal grep (too grandiose)
- Ultra grep (too extreme)
- Uberty grep (too plenty)
- Unzymotic grep (too fab)
- u grep (just about right)

## Why is ugrep fast, aren't all grep just as fast?

There is a lot of BS (pardon me) written on how and why a certain grep tool is or is not fast. It depends. The simple answer is that the latest CPU generations made many of the classic string matching algorithms obsolete. Exploiting modern CPU hardware gives a relatively easy performance gain, i.e. combining the power of SIMD and multi-threading. However, I've designed new methods to avoid costly CPU branching (branches that are hard to predict by the CPU's branch predictor), in favor of using specialized logic and arithmetic hashing techniques to predict matches before attempting an expensive regex pattern match. When a possible match is predicted, a pattern match is performed with [RE/flex](https://github.com/Genivia/RE-flex). This DFA-based regex library is much faster than other libraries such as PCRE2, even when PCRE2's JIT is enabled. I've also made sure that worker threads are optimally load balanced with "lock-free job stealing" and asynchronous IO to minimize overhead.

## Is ugrep evolving?

Yes. Its speed will continue to improve and features will be added. I have ideas to add new stuff.

## Where can I find the tutorial, documentation, and examples?

It's all in one [README](https://github.com/Genivia/ugrep#table-of-contents) on GitHub.

## Can I help?

Absolutely! There are many ways to contribute. I may also post information on work in progress. Me or someone in the team may ask for help now and then. So check it out or contact me directly.

-- Robert