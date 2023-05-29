# Game world

As the game designer, I want to have
- different `Field`s that all implement the same interface and that can render themselves as a 1-character string.
- a `GameWorld` that contains `Field`s in a x*y matrix. The `GameWorld` has x/y dimensions. The `GameWorld` can render itself as a string.
- a `Location` with x/y coordinates
- the ability to request the `Field` from the `GameWorld` by `Location`
- a `Player` with lives and a bug resistance number (0-100)
- a `GameBuilder` that reads the level layout from a file and creates a `GameWorld` for it