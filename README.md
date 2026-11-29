# Containers-OrderPreservingDictionary

[![CI](https://github.com/pharo-containers/Containers-OrderPreservingDictionary/actions/workflows/CI.yml/badge.svg)](https://github.com/pharo-containers/Containers-OrderPreservingDictionary/actions/workflows/CI.yml)
![Pharo](https://img.shields.io/badge/Pharo-13%20%7C%2014%20%7C%2015-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An implementation of multiple dictionaries preserving the order of addition of elements.

## Loading

```
Metacello new
   baseline: 'ContainersOrderPreservingDictionary';
   repository: 'github://pharo-containers/Containers-OrderPreservingDictionary:v1.0.0/';
   load.
```

## If you want to depend on it

```
spec 
   baseline: 'ContainersOrderPreservingDictionary' 
   with: [ spec repository: 'github://pharo-containers/Containers-OrderPreservingDictionary:v1.0.0/' ].
```

## History
I harvested the code from the old SmalltalkHub/PharoExtras repository. Interested archeologues can find relevant commit history there. 
http://www.smalltalkhub.com/#!/~PharoExtras/OrderPreservingDictionary
