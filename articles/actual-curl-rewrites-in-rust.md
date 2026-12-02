# Actual curl rewrites in rust

Вашій увазі пропонується переклад статті [Actual curl rewrites in rust](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust) авторства творця curl Daniel Stenberg. Автор **надав дозвіл на публікацію перекладу** [в коментарях до оригінальної статті](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/#comments). Переклад підготовлений [dolgachio](https://github.com/dolgachio) для спільноти [Open Source UA 🇺🇦](https://t.me/opensourceua).

[November 17, 2026](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/) [Daniel Stenberg](https://daniel.haxx.se/blog/author/daniel/) [27 Comments](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/#comments)

---

For a long time we have received repeated requests for, or questions about, a curl rewrite in rust. Often as a joke, but also seriously.

![](https://daniel.haxx.se/blog/wp-content/uploads/2026/11/orly-rewriting-curl-in-rust.png) 

 A joke from years ago

 In this modern world of AIs, we have only been waiting for someone to prove it possible and now it seems we don’t have to wait anymore.

 This fall seems to be the time of the curl-in-rust takes as we first saw [urlx](https://github.com/jonwiggins/urlx) appear a few months ago, claimed to be_a memory-safe, from-scratch reimplementation of curl and libcurl_ and now in November[curl, rewritten in Rust](https://github.com/kov/curl) –_a rewrite of curl and libcurl in Rust_. This second one confusingly enough not even using a different name.

 This latter one[claims to have spent 8,600 USD](https://claude.ai/artifact/K4BoWt35HQz1xWZBR3bMRD) to make it happen.

##  Writing code once was never the issue

 Writing code _once_ was never the big deal with software and it still isn’t. Sure, it’s fascinating that you can make a set of agents accomplish this in only a few weeks but let’s face it: it could do this because all the AIs of the world have trained on curl code for years. curl is extremely well documented, there are hundreds of existing open source application using its API and there are thousands of test cases to verify the implementation.

 The C code sits there and all the AI needs to do is convert it to rust, then polish until the tests work.

![](https://daniel.haxx.se/blog/wp-content/uploads/2021/04/I-could-write-curl-in-a-3-day-weekend.png) 

 A know-it-all person’s comment from years ago

## curl is the result of time

 curl has come to be what it is thanks to many decisions, lots of time, many users, oceans of feedback and many iterations. Sure, recreating what curl is at any specific single moment in time is certainly doable. Doable, because we have made a perfect specification for that project.

## Behind already

 During the time these agents converted 185,000 lines of C code into 340,000 lines of Rust code (I counted), we merged over 300 commits in the actual curl project. We actually improved curl during these a little more than three weeks. A little over 200 bugfixes actually. 200 bugfixes that none of those rust rewrites have. We also fixed a few vulnerabilities. In another month we have done another 200 and maybe fixed a few more vulnerabilities. Will these clones keep up?

 The constant tweaking, fixing, improving and extending is what makes a software project live, what makes it attractive to users and what makes it able to compete with alternatives.

 That fixing, and occasional new feature, is a direct result of a working community of users, contributors and maintainers. That goes way beyond the source code or which language that is used.

 A primary reason it is hard to make a competing curl alternative is because of the development speed, the development team and the community around curl. It is not because of the chosen language it is implemented in. Only curl can boast decades of ABI and API stability and prove that we know this and can do it well – over time. An alternative that pops up today might be able to do it as well, and _in a few decades we will know if they could_.

## C

 I know I’m repeating myself but: out of the 81 vulnerabilities we have confirmed in curl so far during 2026, 14 were the result of mistakes that most likely would have been avoided had we used a memory-safe language such as rust. That’s 17.3%.

 A Rust implementation of curl would thus still have had 67 of those vulnerabilities.

## No rewrites

 I don’t believe in rewrites into any language. I believe in constant and never-ending polishing, iterating and refactoring.

## Those rewrites

 I should add that I have not been in contact with any of the people behind these rewrites, and if there are two I bet there are more that I just haven’t seen yet. I only know of them because people have pasted me links to their repositories.

 I don’t know what they will do with those projects going forward. Are they anything more than proof of concepts? I presume we will find out.

 They can of course follow along our commits and convert them to rust on the fly if they want – we only do about 11 commits per day on average. Or maybe they ignore the bugreports or maybe they take their projects in other directions?

 I wish them good luck whatever they decide!

## How do I feel about them?

Several people asked me this.

_Imitation is the sincerest form of flattery that mediocrity can pay to greatness_. / Someone

 I’m amused. A little puzzled. Fascinated. They spent their money and effort on _that?_ 

[cURL and libcurl](https://daniel.haxx.se/blog/tag/curl-and-libcurl/) 

[Previous post](/2025/11/10/error-chaining-in-javascript-cleaner-debugging-with-error-cause/) [Next post](/2026/01/12/stop-turning-everything-into-arrays-and-do-less-work-instead/) Ï
