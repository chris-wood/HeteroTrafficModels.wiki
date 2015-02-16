### Keys
* All states hold hash maps which map from source keys to destination keys
    * A key is simply a vector containing the dimension data for that state
    *  EX: If you only have 2 dimensions, a key would simply be `[x y]`
* Dimensions are split between different types, with each type having its own number of indices
* The 1st value in an index always refers to the dimension type
    * The dimension type index is added for you with the various helper functions used for creating keys for different kinds of states (see section 'dimension types' below) -- these functions are in `dcf_matrix_collapsible.m`
        * The 'indices' param has a different number of required indices for each dimension type (detailed below)

### Collapsible States
* These are purely logical states which will not end up in the final transition table
* Any transitions into collapsible states will be 'traveled' and the probabilities split between all of the destination states of the collapsible state

### Dimension Types
* `SuccessState()` - `dcf_state_type.CollapsibleSuccess`
    * There is only 1 'success' state, no need for indices
* `FailState([i])` - `dcf_state_type.CollapsibleFailure`
    * There is 1 failure state per stage
    * `i` indexes to the stage
* `TransmitAttemptState([i])` - `dcf_state_type.CollapsibleTransmit`
    * There is 1 transmit attempt state per stage
    * `i` indexes to the stage
* PacketsizeAttemptState([i]) - dcf_state_type.CollapsiblePacketSize
    * There is 1 packetsize attempt state per stage
    * i indexes to the stage
* `InterarrivalAttemptState([i])` - `dcf_state_type.CollapsibleInterarrival`
    * There is 1 interarrival attempt state per stage
    * `i` indexes to the stage
* `DCFState([i j])` - `dcf_state_type.Backoff`
    * There are a variable number of backoff states per stage
    * `i` indexes to the stage
    * `j` indexes to the the backoff timer chain
* `PacketsizeState([i j])` - `dcf_state_type.PacketSize`
    * There are a fixed number of packetsize states per stage (max packet size).
    * `i` indexes to the stage
    * `j` indexes to the location in the packet size chain
* `InterarrivalState([i j])` - `dcf_state_type.Interarrival`
    * There are a fixed number of interarrival states per stage (max interarrival length).
    * `i` indexes to the stage
    * `j` indexes to the location in the interarrival chain

### Creating new states
1. (optional) Create a new state type if necessary in `dcf_state_type.m`
2. (optional) Create a new state transition type if necessary in `dcf_transition_type.m`
    * If you do this, you'll probably need to update the simulator to deal with the new transition type
3. Create a helper function to create the keys for this state in `dcf_matrix_collapsible.m`
    * In the 1st `methods (Static)` section, create a new function which will create keys for your state
    * This function will take as input whatever indices are unique for your state
    * The output of the function will be a vector where the 1st element is your state type, and following elements are the rest of your indices
    * Use `dcf_matrix_collapsible.Dim(type, indices)` to make this easier as it handles the simple case of appending
    * Add asserts to make sure the caller is giving you valid input with the correct number of indices
4. Create your empty states in `CreateMatrix()`
    * Call `dcf.NewState()` as many time as you need to create all possible state keys for your states
    * If you have some number of states per stage, do this in the for loop which goes from `i = 1:this.nRows`
    * If you have a constant number of states or it doesn't on the number of stages, do it outside the loop (where the success state generation is)
5. Link up your states in `CreateMatrix()`
    * Call `dcf.SetP()` where you need to add a non-zero transition between two states and give it a probability
    * `dcf.SetP()` will take as inputs a source key, a destination key, a probability, and a transition type
    * source/dest key: use the helper functions to generate these keys based on what states you are going from/to
    * Probability from `[0,1]`
    * Transition type used in the simulator. Transitions INTO collapsible states are always of type Collapsible, and when collapsing them, the parent will always take on the type of the OUTWARD transition from the collapsible state.

### Simulation
* `dcf_multinode_simulator.m`
* Takes the transition tables as inputs, and advances time in locksteps
* Looks at the transition type to determine success/fail at each step
* If multiple nodes are attempting to transmit at the same time, it will force them into a fail state
    * It uses a secondary transition table where the failure rate of transmissions is 100% for this
    * It recalculates the probability from the starting state given that it knows it's going to fail