# General

* A Community Resource for Archiving Wireless Data at Dartmouth - [CRAWDAD](http://crawdad.org)
 - DASH and WebRTC video delivery over GENI WiMAX - [link](http://crawdad.org/nyupoly/video/)

#### Markov Analysis of Selective Repeat Type II Hybrid ARQ Using Block Codes 
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/Markov%20Analysis%20of%20Selective%20Repeat%20Type%20II%20Hybrid%20ARQ%20Using%20Block%20Codes.pdf?raw=true)
* Combines ARQ and FEC. Creates bins, where errors tolerated accumulate and retransmission occurs when errors rise above a threshold in one of these bins.

#### Performance Analysis of the IEEE 802.11 Distributed Coordination Function 
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/Performance%20Analysis%20of%20the%20IEEE%20802.11%20Distributed%20Coordination%20Function.pdf?raw=true)
* 2d Markov network, each row is a countdown, the first column of these rows is the actual send packet state.

#### Markov Models for Network-Behavior Modeling and Anonymization 
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/Markov%20Models%20for%20Network-Behavior%20Modeling%20and%20Anonymization.pdf?raw=true)
* Time series models for network traffic behavior in order to group similar traffic. Grouped traffic can be anonymized by statistically mixing network data enough so that individuals in the group can only be identified as being a part of the group.

#### TCP Traffic Classification Using Markov Models 
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/TCP%20Traffic%20Classification%20Using%20Markov%20Models.pdf?raw=true)
* Observable Markov model for determining traffic patterns (may be encrypted) -> applications. Each markov state represents a concrete attribute (payload length, packet direction, connection position). 


#### A joint parametric prediction model for wireless internet traffic using Hidden Markov Model
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/A%20joint%20parametric%20prediction%20model%20for%20wireless%20internet%20traffic%20using%20Hidden%20Markov%20Model.pdf?raw=true)
* Packet level model of constant/variable bitrate traffic. Looks at combination of packet delay, delay variation, and packet size.

### Modeling the 802.11 Distributed Coordination Function with Heterogeneous Finite Load
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/Modeling%20the%20802.11%20Distributed%20Coordination%20Function%20with%20Heterogeneous%20Finite%20Load.pdf?raw=true)
* Analysis of finite load version of the Bianchi paper. Introduce new 'no packet to transmit' nodes (postbackoff) to the markov chain. Constant probability that there are no packets to transmit. 


# Voice

#### Modelling data and voice traffic over IP networks using continuous-time Markov models 
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/Modeling%20Data%20and%20Voice%20traffic%20over%20IP%20Networks%20using%20continuous-time%20markov%20models.pdf?raw=true)
* Begins with 2-state model of traffic, increases in complexity to n-state models with poisson and non-poisson statistics. Gives a gaussian markov model which fits measured IP traffic. Goes over significance of 2nd order density statistics. Provides ON-OFF model for VoIP traffic.

#### Traffic Analysis Attacks on Skype VoIP Calls 
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/Traffic%20Analysis%20Attacks%20on%20Skype%20VoIP%20Calls.pdf?raw=true)
* Class of attacks that compromise privacy of skype calls, attacker creates a HMM on data to verify it is the sender skyping. Identify speech and speakers of skype calls with this data. HMM seems primarily for detecting speech from raw VoIP data.

#### Source Models for Speech Traffic Revisited 
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/Source%20Models%20for%20Speech%20Traffic%20Revisited.pdf?raw=true)
* Studies output of different voice codecs, variable/constant bitrate. Creates a 2d memory markov chain to track statistical data.

#### Analysis and Modeling of Voice over IP Traffic in the Real Network 
* [link](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/Analysis%20and%20Modeling%20of%20Voice%20over%20IP%20Traffic%20in%20the%20Real%20Network.pdf?raw=true)
* More nuanced markov model, adds "long burst" for long background noise transmission, and still has "normal speech" and "long silence". Talkspurt/silent exponential dropoffs work well for english, japanese, and italian but not thai.


# Web

#### Markov models of internet traffic and a new hierarchical MMPP model 
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/Markov%20models%20of%20internet%20traffic%20and%20a%20new%20hierarchical%20MMPP%20model.pdf?raw=true)
* Contains survey of recent models, focusing on Markov models, pseudo-long-range-dependence, and criticism of trace based models. Proposes Markov Modulated Poisson Process model layered into a hierarchy of session->flow->packet. Contains 5 tuning parameters to fit different kinds of traffic or fit to specific traces.

#### Traffic Analysis of the HTTP Protocol over TLS 
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/Traffic%20Analysis%20of%20the%20HTTP%20Protocol%20over%20TLS.pdf?raw=true)
* Hidden Markov model of HTTPS traffic. Trained on data, not analytical.

#### Characterizing and Modeling Internet Traffic Dynamics of Cellular Devices 
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/Characterizing%20and%20Modeling%20Internet%20Traffic%20Dynamics%20of%20Cellular%20Devices.pdf?raw=true)
* Large scale measurements from actual cell carriers. Zipf-like model to capture application traffic. Markov model to capture internet traffic. 


# Video

#### Three-dimensional absorbing Markov chain model for video streaming over IEEE 802.11 wireless networks
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/Three-dimensional%20absorbing%20Markov%20chain%20model%20for%20video%20streaming%20over%20IEEE%20802.11%20wireless%20networks.pdf?raw=true)
* Markov chain model to represent packet transmission time when ARQ+FEC is used for media transmission. Adjust the FEC params to achieve higher video quality and reduce network overhead. The 2D previous version of this markov model is in "Video streaming over wireless packet networks: an occupancy-based rate adaptation perspective" (Hassan, Krunz). A markov chain is absorbing if there exists a state where once there you cannot leave and you can reach there from every other state. 

#### A two-level Markov model for packet loss in UDP/IP-based real-time video applications targeting residential users
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/A%20two-level%20Markov%20model%20for%20packet%20loss%20in%20UDP+IP-based%20real-time%20video%20applications%20targeting%20residential%20users.pdf?raw=true)
* Packet loss at the final hop to residential is not well studied. Through experimentation, current markov/gilbert models do not properly match the real world. New 2-level markov model.

#### A Model for TCP-based Video Streaming
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/A%20Model%20for%20TCP-based%20Video%20Streaming.pdf?raw=true)
* Stop-and-wait and continuous play and dropping packets both have downsides in TCP video streaming. Markov model looks at performance in different situations in order to suggest when to use each.

#### Modeling, Simulation and Analysis of Video Streaming Errors in Wireless Wideband Access Networks
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/Modeling,%20Simulation%20and%20Analysis%20of%20Video%20Streaming%20Errors%20in%20Wireless%20Wideband%20Access%20Networks.pdf?raw=true)
* Modeling via bit error rate, packet error rate, and burst error length. Evaluate PSNR and MOS values for quality post decode and then also post network traversed decode.

#### Modeling an Adaptive-Rate Video-Streaming Service Using Markov-Rewards Models
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/Modeling%20an%20Adaptive-Rate%20Video-Streaming%20Service%20Using%20Markov-Rewards%20Models.pdf?raw=true)
* Use Markov-Reward-Chain to measure the QoS of an adaptive rate VoD. Reserve higher priority channels for the lower quality streams, then layer higher quality streams on top of this. 

#### Efficient Traffic Prediction Algorithm of Multimedia Traffic for Scheduling the Wireless Network Resources
* [link](http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=4382119)
* Describes MPEG4 VBR encoding with IBBPBBPBBPBB GOP (group-of-picture) pattern. I (itra) frames, standalone. P (predictive) frames, reference motion data in previous I or P frames. B (bidirectional-predictive) frames reference either the previous or next I or P frame. The size of each of these frames is estimated by using cubic splines. 

#### A Markov Modified Model of H.264 VBR Video Traffic
* 

#### H.264 Scalable Video over Finite-State Markov Chain Wireless Channels
* 

#### Markov Model of H.264 Video Sources Performing Bit-Rate Switching
* 

#### Efficient Traffic Prediction Algorithm of Multimedia Traffic for Scheduling the Wireless Network Resources
*

#### MPEG-4 and H.263 video traces for network performance evaluation
* [link](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.120.375)
* [traces](http://www-tkn.ee.tu-berlin.de/research/trace/trace.html)
* Provides frame size traces for various qualities of encoding of different movies.

#### Video Traces for Network Performance Evaluation
* [link](http://trace.eas.asu.edu/publications/H264_QuRefMay09.pdf)
* [traces](http://trace.eas.asu.edu/tracemain.html)
* H.265, H.264, and other traces of video.

# Other

#### An Analytical Model of a BitTorrent Peer 
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/An%20Analytical%20Model%20of%20a%20BitTorrent%20Peer.pdf?raw=true)
* Analyzes single peer connection to their 'peer set' (subset of peers which one actually connects to) instead of entire network. Looks only at cooperative peers (those which upload also), called a 'tagged peer'. Gives state transition table for various events like new peers enter, a seed aborts connection, etc.

#### A Markov Model of Server to Client IP traffic in First Person Shooter Games 
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/A%20Markov%20Model%20of%20Server%20to%20Client%20IP%20traffic%20in%20First%20Person%20Shooter%20Games.pdf?raw=true)
* Games are not tolerant towards packet loss, jitter, or latency. Upstream generally static, downstream is dependant on number of players heavily. Uses Autoregressive markov model of order 1 (AR(1)). Each time interval, client actions either contribute no data or L bytes. Use 2-state markov chain and empirically find the probabilities of these two states, then extrapolate to an N-player game.