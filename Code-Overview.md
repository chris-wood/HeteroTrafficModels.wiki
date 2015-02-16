### Keys
* All states hold hash maps which map from source keys to destination keys
    * A key is simply a vector containing the dimension data for that state
    *  EX: If you only have 2 dimensions, a key would simply be [x y]
* Dimensions are split between different types, with each type having its own number of indices
* The 1st value in an index always refers to the dimension type
    * The dimension type index is added for you with the various helper functions used for creating keys for different kinds of states
    * dcf_matrix_collapsible.m : SuccessState(), FailState(indices), DCFState(indicies)
        * The 'indices' param has a different number of required indices for each dimension type (detailed below)

### Collapsible States
* These are purely logical states which will not end up in the final transition table
* Any transitions into collapsible states will be 'traveled' and the probabilities split between all of the destination states of the collapsible state

### Dimension Types
* SuccessState() - dcf_state_type.CollapsibleSuccess
    * There is only 1 'success' state, no need for indices
* FailState([i]) - dcf_state_type.CollapsibleFailure
    * There is 1 failure state per stage
    * i indexes to the stage
* TransmitAttemptState([i]) - dcf_state_type.CollapsibleTransmit
    * There is 1 transmit attempt state per stage
    * i indexes to the stage
* PacketsizeAttemptState([i]) - dcf_state_type.CollapsiblePacketSize
    * There is 1 packetsize attempt state per stage
    * i indexes to the stage
* InterarrivalAttemptState([i]) - dcf_state_type.CollapsibleInterarrival
    * There is 1 interarrival attempt state per stage
    * i indexes to the stage
* DCFState([i j]) - dcf_state_type.Backoff
    * There are a variable number of backoff states per stage
    * i indexes to the stage
    * j indexes to the the backoff timer chain
* PacketsizeState([i j]) - dcf_state_type.PacketSize
    * There are a fixed number of packetsize states per stage (max packet size).
    * i indexes to the stage
    * j indexes to the location in the packet size chain
* InterarrivalState([i j]) - dcf_state_type.Interarrival
    * There are a fixed number of interarrival states per stage (max interarrival length).
    * i indexes to the stage
    * j indexes to the location in the interarrival chain