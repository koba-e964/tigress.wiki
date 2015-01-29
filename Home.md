# Tigress
## Overview
This project contains a tiny interpreter/compiler for Tigress, a subset of Tiger language ([reference](http://www.cs.columbia.edu/~sedwards/classes/2002/w4115/tiger.pdf)).

## Grammar
Grammar of Tigress is similar to Tiger, but there are some modifications. The major difference between them is the array creation. While we create an array by `type-id [ expr ] of expr` in Tiger, we create one by `new type-id [ expr ] OF expr` (for the simplicity of parser) in Tigress. Besides, there are some features that are not supported in Tigress.