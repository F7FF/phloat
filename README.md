# Phloat

Phloat is a Python module that introduces the `phloat`, a datatype, short for "Physicist's Float".

### History:
    I originally came up with this idea during a PHYS lab at CapU, during which we were running through the rules of statistics and derivations to propagate error. We were *supposed* to use the proper method, finding partial derivatives of each parameter, but that was tedious and boring, so most of us simply used simple substitution rules and just ignored the fact that our error margins were unusually large. Hey, we were freshmen!

    When using the subsitution rules, it becomes quite simple


### An example:
    Say you have two pieces of wood, you measure one to be 15cm and one to be 20cm, but you arn't sure beyond that because the lines on the ruler are wonky. You're only confident that the pieces of wood are 15±1cm and 20±1cm.

    In this first example, I'm sure you can see how you have 45±2cm of wood in total (somewhere between 43 and 47cm)... but what if you're trying to frame a painting, how much *area* can you cover? This means multiplying the two together, which means you end up with an area between 19*43 (the smallest possible piece) and 21*47 (the largest possible area), meaning you have somewhere between 817cm^2 and 987cm^2. 

### Use:

  For now, this is simply intended to be copied into a working directory and imported with `import phloat as p` or similar. In future, I hope to make this accessible on PIP... we'll see about that.
