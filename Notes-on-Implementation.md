My notes mostly created before starting the dojo.   

I found myself having to find out what a bloom filter was.  Reacquaint myself with hashing, bit shifting and a little rusty in the programming environment.

My first thoughts almost always turn to design.  What classes might be needed, what data structures?  How will they collaborate?  This quickly turns into a rabbit hole, but still useful in getting immersed in the problem.

I turn to tests and the candidate tests and listing those out - cues taken from Kent Beck and J Brains.  Several questions pop up during this process, I will need to find out some unknowns.  I need to think through my understanding of the mapping of the logic/algorithm to the programming language.  Try to write out everything to empty the mind and not forget.  Here are the photos of the notes https://goo.gl/photos/Nykonh3Ew53jz8Nn7

Getting down to coding was with a little trepidation, as I'd not done this sort data structure and problem for some time.

Getting the environment and a file checked in was a decent place to start.  A micro step.

The next micro test is to implement the kernel test, an empty string is spelt correctly.  Got that passing.  Obviously not a usable program, but the goal is to build to usable with tested always working code although incomplete.

The algorithm started with the non-optimal solution, no bitmap at all, till it progressed to the point where the bitmap should be introduced - doing anything more was a diminishing return.  The temptation was to build in bigger steps by adding more code and perhaps more than needed, it happened at least once.  It's still useful to learn how much to push.  Sometimes you don't know where the line is until you cross it.  It doesn't take long in TDD.

The test approach takes its cues from xUnit patterns by Gerald Meszaros.  Can be somewhat verbose, but I prefer that to excessive in-lining.  It's an approach I prefer and others may not.  I'd make my case for it and see where it lands.  Team can make it's decision and I'd be happy with it.  

The implementation drove itself to two classes, A class for the client (spellChecker) to use and a collaborator (hashStrategy) that would handle the details of hashing the words.  Aiming to be expressive in the code as possible with intent revealing names in both tests and implementation code.  

Javascript, I found, has statements that seem more readable for manipulating the hash value to obtain the bits for the hash indices.  I opted to use those to assist in readability.   There are some comments that suggest more refactoring could occur.  As it stands it fits to Beck's 4 rules for the most part (the tests has some duplication, but not excessive, some magic numbers about yet still simple), but it feels like it could go elsewhere - especially the hashing algorithm and the check for existence, this being absolute rather than maybe.  But not yet.

The spellChecker had the bitMap of words.  Working with a small dictionary of words, it worked with words that should be in the dictionary and those that shouldn't.

What about a load scenario.  A larger dictionary of words, like the huge amount provided in dojo instructions.  For this a new fixture was created and a brute force load of all the words into the bitmap was made.  This pushed the implementation beyond it's limit.  It created many 'collisions' in the hash map.  It had become unreliable, that point was probably a lot earlier than the test data warranted.  

I had an implementation, it worked for a small set of words but it's not yet fit for purpose. A spell checker would need to be reliable for something like a person sitting on their word processor to use.  So, the implementation needs more work.  The hashmap needs to big bigger.  It will only allow up 1024 bits to be indexed.  That's a limit.  Ideas of larger bitmaps, buckets of bits come to mind.  Maybe there is something I'm not even aware of, yet to be discovered.


