This is by design and will not be "fixed" by re-evaluating rules when sending an email.

We have had discussions about this two or three times in the past to decide if we wanted to re-evaluate envelopes or not at runtime, and every time we came to the conclusion that: no we don't.

So, there are several reasons for that:

1- we want to be deterministic, we want to know exactly what happens to an envelope that's accepted;

Based on the ruleset and the envelope, we should be able to determine precisely the path an envelope will take, how many envelopes it will generate after aliases expansion, etc, etc... and we want to know this BEFORE accepting the envelope to avoid failing later in the code-path.

Once we accepted an envelope, we can't "re-evaluate" it at runtime because that could lead to ambiguity: An envelope in the queue may be the result of a previous expansion and we may not want it to be expanded. Or an envelope may have expanded many other envelopes which are still in the queue, or which have been sent and which would lead to duplicates. Or envelopes that were allowed could now suddenly be disallowed. Or envelopes which were local could suddenly need to be relayed, or the other way around. Coping with all these would need a lot of code to try to be smart about what the user wants, and OpenSMTPD doesn't want to be smart, it wants to be predictable.

Not to mention that all queue operations, including expansion, needs to be performed atomically. Since we can't expand atomically, we need to move the envelope off-queue, expand it, then move back all envelopes to the queue. If the server is aborted while the envelope if off-queue, we're in a bogus state where an envelope we accepted is no longer in queue and we don't know precisely what to do with it. What if the configuration file changed again while it was off-queue ?

It's a huuuuuuge can of worms.

When we perform the ruleset match at creation time and do not alter it, we have a deterministic behaviour even after a ruleset change. We know that envelopes will be processed the way they were supposed to be processed when they were accepted. If the ruleset changes, we know precisely how the change will impact this before even changing the rules. If the rules contradict what we want, the envelope fails and generates a bounce.

When we perform the ruleset matching at runtime, we lose this behaviour and not only we don't know ahead of time what an envelope will become if rules changes, but we also need to add tons of code to make OpenSMTPD gracefully cope with all the possible changes (local->relay, relay->relay via, etc ...), code that follows no standard rule but just our intuition that they're what the user want, and which will very likely NOT be what the user wants ;-)

Our behavior couldn't be simpler:

a) Process an envelope the way it was accepted.
b) Bounce if new configuration prevents this.

2- configuration doesn't change often, we don't want to make things more complex for that case

With the table API, most of the dynamic logic is isolated from the ruleset, therefore once your ruleset is written, you will very likely not touch it on a regular basis. After they were correctly setup, ALL of the systems I currently work with (in very dynamic environments), have not had ruleset changes that invalidated envelopes in months if not years.

That's not to say the use-case isn't valid, but it's a strong indication that the use-case is rare enough that it's not worth adding an amazingly complex amount of code in the middle of code that's used to process every single envelope ... to deal with this one case that will happen every now and then, usually when you first start setting up a server and the ruleset is not yet "stable". This would amount to penalizing and making things more complex for ALL envelopes, always, and just for that one case that almost never happens.

Again, our behavior may not be "smart" but it is predictable and sane, no surprise !

3- envelope updates due to configuration changes is an administrative update

Instead of OpenSMTPD trying to be smart, we believe that it's up to the postmaster to decide what should be done with envelopes that the ruleset no longer allows.

Either the postmaster can flush the queue before changing the ruleset, or he can update the envelopes to respect the new ruleset. We have a ticket opened ( #237 ) to extend the smtpctl utility and make it easier for a postmaster to manually convert envelopes, instead of using a text editor.
