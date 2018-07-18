Here is the list of central goals I have for Agrippa's Trilemma, and some
insight on my intentions in the game's development.

Maintainability and Scalability
-------------------------------

After "completing" Cheese Quest in Python, there came a point where
continuing development [become too much of a pain to be worth
it](https://github.com/EvanQuan/CheeseQuest/wiki/Development-History#completion-and-abandonment).
I thought rewriting the game from scratch in an object-oriented manner would
help solve some of the problems I had in maintaining and improving the
codebase.


Game Mechanics and Balance
--------------------------

The original Cheese Quest wasn't really constrained mechanically from the
programming end. At least with respect to the short to medium term goals I had
in adding stuff I already had idea on how I would go about solving them. It
would simply a manner of putting in the time to implement the features and
playtesting to get the balance right.


Loading and Saving
------------------
This may actually one if not the central goals I had since the beginning of the
game's development. Figuring out how I could serialize and deserialize Java
objects in text files was actually one of the very first things I started
working on because I knew that this was central to how the rest of the game was
to be designed. [I already designed Cheese Quest 1 to work around the inability
to save](https://github.com/EvanQuan/CheeseQuest/wiki/Notes-of-Design-Decisions#alternatives-to-saving)
and I didn't want to continue having to work with that limitation.
