Check out /home/g/Documents/python/2022 Pycon for draft content etc

Abstract:
In 2001, the Ninth Annual International Python Conference was called “It Fits Your Brain” but is that still true two decades later? Is a language with asyncio, walrus operators, and structural pattern matching still brain-sized? In this talk, we explore the benefits of restricting / deprecating the use of certain language features with the goal of effectively shrinking the language. Given a choice between various alternatives, which should we prefer as the “obvious way of doing things”? What would a more opinionated Python look like? Although the specific choice made is arguably less important than the fact of there being a single choice not everyone will agree with our views so question time should be lively!

Broad principles:

Programming opportunity cost - you do one thing on code you're not doing another - could that other use of time have been better e.g. fewer tests and more refactoring

Dogma: Unit Test Everything

Always / never type hint

When to refactor (including renaming things)

How much documentation

When to use / avoid lambdas

When to use comprehensions (and when to loop)

When to go OO; when a plain old function is what you need

When to ask forgiveness; when to seek permission (Alex Martelli)

etc


https://lwn.net/SubscriberLink/875441/c29a2006cf489b7f/

>     Ethan Furman liked the idea but would rather see a different operator (perhaps "?=") used because of the potential confusion with the walrus operator.
    
?=


On a note related to our talk, someone reminded me today of https://www.amazon.com/JavaScript-Good-Parts-Douglas-Crockford/dp/0596517742, which posits that JavaScript has a lot of rubbish, and that by not using any of that you can actually get a good language out of it. Are we essentially proposing "Python - The Good Parts" because of rubbish like walruses?

We sometimes think about features we should steal from other languages. Often making Python great will be about not stealing some things. E.g. the HHHh command in the AHHH language - it does the following: "Square the value of the current memory cell and store it in the current memory cell".

https://github.com/KyleM73/AHHH

"Turning 'wat' into 'why'" - Katie McLaughlin (Kiwi Pycon X) https://www.youtube.com/watch?v=AxJB2sWMS-k

The Worst Programming Language Ever - Mark Rendle - NDC Oslo 2021 https://www.youtube.com/watch?v=vcFBwt1nu2U&ab_channel=NDCConferences

The pit of success - making it easiest to do the right thing.

He want the pit of fail - actually, "The Booby-trapped Aztec Temple of Fail"

Ben -  
> One of the things we've discussed previously that I think
> could be a key point in the presentation is the idea of readability.
> It's an idea that everyone agrees is good and Pythonic (Zen of Python
> etc.), but we can establish the position that readability doesn't just
> mean "English-like" but means the code is easily understandable (e.g.
> you can quickly simulate what the code does in your head) for someone
> who is familiar with the language. From there, we can argue that
> adding all of these new features makes Python less readable - there's
> more syntax/paradigms that you need to keep in your head and
> understand how they all interact (e.g. the gotchas of pattern matching
> syntax).