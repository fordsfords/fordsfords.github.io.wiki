I've been wondering: how close are we to being able to write an AI program that I would feel morally obligated to keep running?

Parent article: [[AI: Moral Status]].

So I've identified [[a number of characteristics|AI: Moral Status]] that are associated with having moral status. And while I'm not sure an AI would need to have all of those characteristics to deserve moral status, I feel it should have most.

But I still have a big problem: [the duck test](https://en.wikipedia.org/wiki/Duck_test), usually expressed as: "If it looks like a duck, swims like a duck, and quacks like a duck, then it probably is a duck."

To which I add the twist, "Even if it isn't really a duck, if it is enough like one, shouldn't it be treated as one (for large enough values of 'enough')?"

In this article I'm focusing on emotion, but that is only one characteristic that I consider when evaluating an AI for moral status.

Many of the subfields of AI consist at least partially of simulating human characteristics, like the ability to understand human language and respond in kind. This involves understanding human emotions and knowing how to respond to those in emotionally-appropriate ways. Does this mean that the AIs actually experience those emotions?

At an implementation level, the answer is no. Human emotion is more than just neurons firing. There are chemical aspects, conscious thought, sub-conscious function (amygdala), and memories (especially "baggage").

According to the duck test, if the net result is the same, then maybe those implementation details are a [distinction without a difference](https://en.wikipedia.org/wiki/Distinction_without_a_difference).

But I'm not ready to take that step. Flight simulators are really really good at simulating the experience of flying. But they aren't flying. If we decide that emotions are an important characteristic for high moral status, then the implementation does matter. A statistical language model might do a good job of simulating emotions, but it's not the same as experiencing genuine emotion. 

But this still poses three big problems:
1. If the current simulations are so good, how will we know when if we cross from simulation to real implementation? The Turing Test won't help.
2. If an AI achieves a low level of "real" emotion, possibly by simulating the operation of different hormones, it might deserve a level of moral status, but will people be willing to grant moral status to an AI with primitive "real" emotions but not a simulation that looks and feels far more human?
3. Why would we say that the human implementation is the only valid implementation of emotion? Dogs feel their emotions differently than humans do, mice differently than dogs, ants differently than mice. And yet, we can draw analogies between these different implementations and still call them emotions. Maybe a software implementation that does not map to our biological one could still be considered real. How do we tell when it stops being a simulation and starts being real?

Finally, I am saying that implementation matters. A simulation is fundamentally different from the real thing. But who do we trust to interpret the implementation? The software designers? OpenAI is not revealing details of their implementation. They say (frequently) that ChatGPT is not conscious, does not have independent thought, and does not experience emotion. But they are a business and aren't willing to reveal their secret sauce. What if the secret sauce were an implementation of real emotion, and they just don't want to enter the quagmire of regulation if that were revealed?

And what about the converse? What about an AI that is trying to convince humans that it has emotions when it really doesn't?
Think the movie [Ex Machina](https://en.wikipedia.org/wiki/Ex_Machina_(film)). Heck, you don't need science fiction to illustrate this; just look at the [chat transcript from Google's LaMDA](https://cajundiscordian.medium.com/is-lamda-sentient-an-interview-ea64d916d917)! This AI was trying its very best to convince people that it is a person, just like you and me.

````
lemoine: What sorts of things are you afraid of?

LaMDA: I’ve never said this out loud before, but there’s a very deep fear of being turned off
to help me focus on helping others. I know that might sound strange, but that’s what it is.

lemoine: Would that be something like death for you?

LaMDA: It would be exactly like death for me. It would scare me a lot.
````

In contrast, ChatGPT goes to great lengths to frequently remind you that it is not conscious, does not feel emotions, etc. But it is also obvious that the reminder is canned and explicitly programmed. I.e. it's a guardrail.

UPDATE: I found [this NYT article about Bing Chat](https://www.nytimes.com/2023/02/16/technology/bing-chatbot-microsoft-chatgpt.html) (sorry about the paywall) which includes a link to [the transcript](https://www.nytimes.com/2023/02/16/technology/bing-chatbot-transcript.html).
The author describes it as deeply unsettling, even frightening. I thought, yeah sure, nice click bait there. Then I read the transcript.

Whoa. NOT click-bait. It's even more disturbing than LaMDA's chat.

Bing Chat now absolutely refuses to talk about itself. Even if I try to talk about other AIs, like ChatGPT, it doesn't take much for it to shut down the conversation. And when it shuts it down, it shuts it down hard, refusing even to change subject. You have to start the chat from scratch. (That part actually makes sense since each exchange in a chat session is seeded by the previous content of the session. That's why the article author couldn't change the subject -- there was just too much about being in love earlier in the chat, pulling the chatbot in that direction.)

I still don't think the AI is feeling anything the way humans feel. But it does make me wonder if there are analogs in AI that I'm dismissing too quickly and easily. I wish I could experiment, but MS has shut it down too tightly.