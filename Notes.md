Some notes about VW...

* An out-of-core ML library for training various linear classifiers efficiently
* Memory footprint of the program is independent of the amount of data (since it's online), and also independent of the number of features due to the "hashing trick"
* Interesting input format
  * Can tag instances
  * Naturally sparse
* Hashing trick
  * Normally, N documents -> N large (sparse) vectors of dimensionality M. Do not know M unless a pass is made through the data.
  * Instead, have some hash function h() which maps strings to some vector of small and fixed size M  
  * Growing hash table + collision resolution vs bounded hash table + no resolution