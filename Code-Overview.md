### Keys
* All states hold hash maps which map from source keys to destination keys
** A key is simply a vector containing the dimension data for that state
** EX: If you only have 2 dimensions, a key would simply be [x y]
* Dimensions are split between different types, with each type having its own number of indices
* The 1st value in an index always refers to the dimension type
** The dimension type index is added for you with the various helper functions used for creating keys for different kinds of states
** dcf_matrix_collapsible.m : SuccessState(), FailState(indices), DCFState(indicies)
*** The 'indices' param 

### Dimension Types
* 