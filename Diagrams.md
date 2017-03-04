# Sequence Diagram
## by Alannah Oleson
![battleship sequence diagram](http://web.engr.oregonstate.edu/~olesona/cs361/proj3/battleship_sequence.png)


# Class Diagram 1: Project 2 Structure
## By Rebecca Farnham
![battleship class diagram](http://web.engr.oregonstate.edu/~farnhamr/CS361/UMLClassDiagram_1.jpg)
### Notes:
- There is only one ``BattleshipModel`` per run.
-``BattleshipModel`` has a compositional relationship with ``Ship`` because the game instance always has ten unique ``Ship``s as attributes. There are not ships being used outside the game instance.
- ``BattleshipModel`` has an aggregated relationship with ``Coordinate`` since the game instance maintains five ``ArrayList``s of ``Coordinate``s as well as using new ``Coordinate``s for setting the ship locations. ``Coordinate`` objects are used outside the game instance such as in the ``Ship`` class. 
- ``Ship`` has an aggregated relationship with ``Coordinate`` since all ships always have two unique ``Coordinate``s as attributes (``start`` and ``end``). As stated above, there are other instances of coordinate, such as ones used in ``BattleshipModel``.

# Class Diagram 2: Planned Project 3 Structure
## by Annie Lei
![expected structure class diag](http://i.imgur.com/EKelbwT.jpg)
### Notes:
- There is only ever one instance of ``BattleshipModel`` per run.
- ``BattleshipModel`` has a compositional, "has-a" relationship with ``Ship`` since the game instance always has ten unique ``Ship``s as attributes (the player's ships and the computer's ships). There is no point in having a ``Ship`` instance that lives outside a game instance (except perhaps for use in automated tests in order to verify that ``Ship``'s default constructor is working as expected).
- ``BattleshipModel`` has an aggregated "uses-a" relationship with ``Coordinate`` since the game instance maintains five ``ArrayList``s of ``Coordinate``s that keep track of hits, misses, and ship occupations. The hits and misses ``ArrayList``s in particular could maintain an infinite number of ``Coordinate`` objects, since we are not doing anything to prevent the recording of duplicate hits or misses. In any case, there is still meaning in having ``Coordinate`` objects exist outside the game instance-- for example, the ``Ship`` class uses them too. They are simply representations of "locations" on the game boards, and it does not matter so much whether these game boards actually exist at any given time.
- ``Ship`` has an aggregated "has-a" relationship with ``Coordinate`` since all ships always have two unique ``Coordinate``s as attributes (``start`` and ``end``). Again, there is still meaning in having ``Coordinate``s outside ``Ship`` instances; they simply represent locations, and they are used in the ``BattleshipModel`` instance to keep track of who is winning/where player ships are.
- ``Military`` and ``Civilian`` are generalized subclasses of ``Ship``. ``Military`` inherits everything and adds a new attribute, ``stealth``, while ``Civilian`` also inherits everything and adds a new method, ``one_hit``.


# Class Diagram 3: Actual Project 3 Structure
## by Katherine Bajno
![UML Diagram Actual Structure](http://web.engr.oregonstate.edu/~bajnok/CS361/UML31.PNG)
###Notes:
- See above notes for Diagram 2 for reasoning about relationships. Our actual relationships and expected relationships did not differ, just some variables and methods.