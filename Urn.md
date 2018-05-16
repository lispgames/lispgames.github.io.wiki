## [Main website](https://squiddev.github.io/urn/)

Urn is a lisp dialect developed by [SquidDev](https://github.com/SquidDev) and [demhydraz](https://hydraz.club)
which focuses on minimalism. It compiles down to a standalone Lua file (works on 5.1, 5.2, 5.3 and JIT) which can
be ran from the command line or in any program that has a Lua scripting environment. It has many modern features
and a well-documented compiler interface and standard library.

## Löve2D
It is possible to write Löve2D games in Urn using the [Bindings](https://gitlab.com/Lignum/urn-love2d-bindings).
Here is an example of how you make a "Hello, world!" program for Löve2D using Urn:
```cl
(import love/love (defevent))
(import love/graphics)

(defevent :draw ()
  (love/graphics/print "Hello World" 400 300))
```
Save this as `main.lisp`, then do the following steps:
```
$ git clone https://gitlab.com/Lignum/urn-love2d-bindings.git love
$ urn main.lisp -o main
$ love .
```
Now your game is up and running!

## Games
- [Need for Seeds](https://tmw.itch.io/need-for-seeds), written for [Lisp Game Jam 2018](https://itch.io/jam/lisp-game-jam-2018)