In the future, we're going to enable users to fine tune generative AI models for their own needs, using embeddings they've created with us. However, in April 2023, new techniques of fine tuning models have emerged. These techniques are a big deal, because they are allowing open source models to compete with Google, OpenAI, and so on!

These techniques are allowing us to compete with the landed gentry because they are really good at training the fundamental models to a particular use case (a fundamental model is the one that takes months and millions to train, like GPT-x, or Llama).

I did not expect, and most people did not expect, that open source would be able to crush the big guys, with much less money. Especially considering that all the academic talent has joined the big guys - that is, big tech is eating academia's lunch. Very surprising development.

Here's how it works. When you fine tune a model, you take the already-existing big LLM (for instance), and you keep training it as normal, but on your particular data. Hurray! It learns about you.

However, this is expensive. Big models are big! They have billions of parameters, that is neurons, the means by which they think and make judgments about the world. All these parameters have to be updated as you train, which costs money to run the expensive GPUs.

There is another way: instead of training all the parameters, just train the later layers of neurons. After all, if you are learning to play tennis, we don't take you all the way back to like 1 year old and teach you how to walk again. There isn't a Tennis Walk, it's just Walking! Instead we focus on adult skills.

In the same way, the earlier layers of parameters are how the model starts learning basic concepts (okay, this is a dot, here is an edge, let's put them together to start figuring out what "cat" is). The later layers are impossible to interpret but represent higher-order concepts.

There are a couple ways of doing this. One is "input prefixing," where add a prefix to the input to the later layers. Another is LoRA, where you add a matrix that learns on its own and can be even more targeted and memory-efficient.

This will be really cool to build and add to the platform.