# Basics

In Nadya, you move variables around a factory on conveyor belts, and combine them to create new variables. Belts can either go horizontally with `_` or vertically with `|`. The floor of the factory is represented with periods `.`. A trivial program in Nadya might just be a factory floor.

```
....
....
....
....
```

To make it a bit more interesting, we want to add some belts.

```
....
.__.
..|.
....
```

However, belts on their own have no direction! An output `W` is required for the belts to find their direction.

```
.....
.|...
.__..
..|..
..W..
.....
```

When Nadya reads a `.nya` file, it first looks for the output, and finds all of the paths to it with a breadth-first search. This means that each belt will always take the closest route it can to get to the output. Also, there can only be a single output in a Nadya program. Here's a diagram of each belt replaced with a direction that it moves:

```
.....
.>v..
..v..
..W..
.....
```

# Gotchas (bugs in disguise)

## Borders

The border of the factory must be surrounded by floor `.`. This Nadya program would crash:

```
...
1_W
...
```

But could be fixed like:

```
.....
.1_W.
.....
```

## Belts

Belts can't run parallel to one another. This is a current limit of the language and may be resolved in a future version.

```
.....                  .....
.v<<.  <-- directions  .---.
.>>>.  belts -->       .---.
.....                  .....
```