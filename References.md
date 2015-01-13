# General

#### Markov Analysis of Selective Repeat Type II Hybrid ARQ Using Block Codes 
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/Markov%20Analysis%20of%20Selective%20Repeat%20Type%20II%20Hybrid%20ARQ%20Using%20Block%20Codes.pdf?raw=true)
* Summary

#### Performance Analysis of the IEEE 802.11 Distributed Coordination Function 
* [pdf](https://github.com/chris-wood/HeteroTrafficModels/blob/master/References/Performance%20Analysis%20of%20the%20IEEE%20802.11%20Distributed%20Coordination%20Function.pdf?raw=true)
* Summary

#### Markov Models for Network-Behavior Modeling and Anonymization 
* [link](http://www.cs.columbia.edu/~jebara/papers/cucs-029-11.pdf)
* Time series models for network traffic behavior in order to group similar traffic. Grouped traffic can be anonymized by statistically mixing network data enough so that individuals in the group can only be identified as being a part of the group.

#### TCP Traffic Classification Using Markov Models 
* [link](http://pam2010.ethz.ch/TMA/papers/TMA2010_p10.pdf)
* Summary

#### A joint parametric prediction model for wireless internet traffic using Hidden Markov Model
* [link](http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=6037074)
* Packet level model of constant/variable bitrate traffic. Looks at combination of packet delay, delay variation, and packet size.

### Modeling the 802.11 Distributed Coordination Function with Heterogeneous Finite Load
* [link](http://www.rawnet.org/2006/rawnet_malone.ps)
* Summary


# Voice

#### Modelling data and voice traffic over IP networks using continuous-time Markov models 
* [link](https://research.aston.ac.uk/portal/en/theses/modelling-data-and-voice-traffic-over-ip-networks-using-continuoustime-markov-models(ac0409c9-be09-40d9-ae16-6e515dbb85dc).html)
* Begins with 2-state model of traffic, increases in complexity to n-state models with poisson and non-poisson statistics. Gives a gaussian markov model which fits measured IP traffic. Goes over significance of 2nd order density statistics. Provides ON-OFF model for VoIP traffic.

#### Traffic Analysis Attacks on Skype VoIP Calls 
* [link](http://engagedscholarship.csuohio.edu/cgi/viewcontent.cgi?article=1108&context=enece_facpub)
* Class of attacks that compromise privacy of skype calls, attacker creates a HMM on data to verify it is the sender skyping. Identify speech and speakers of skype calls with this data. HMM seems primarily for detecting speech from raw VoIP data.

#### Source Models for Speech Traffic Revisited 
* [link](http://www3.informatik.uni-wuerzburg.de/TR/tr426.pdf)
* Studies output of different voice codecs, variable/constant bitrate. Creates a 2d memory markov chain to track statistical data.

#### Analysis and Modeling of Voice over IP Traffic in the Real Network 
* [link](http://search.ieice.org/bin/summary.php?id=e89-d_12_2886)
* Summary


# Web

#### Markov models of internet traffic and a new hierarchical MMPP model 
* [link](http://www.sciencedirect.com/science/article/pii/S0140366405000824)
* Contains survey of recent models, focusing on Markov models, pseudo-long-range-dependence, and criticism of trace based models. Proposes Markov Modulated Poisson Process model layered into a hierarchy of session->flow->packet. Contains 5 tuning parameters to fit different kinds of traffic or fit to specific traces.

#### Traffic Analysis of the HTTP Protocol over TLS 
* [link](http://www0.cs.ucl.ac.uk/staff/G.Danezis/papers/TLSanon.pdf)
* Hidden Markov model of HTTPS traffic. Trained on data, not analytical.

#### Characterizing and Modeling Internet Traffic Dynamics of Cellular Devices 
* [link](http://www2.research.att.com/~jiawang/Sigmetrics2011-CellularNetworkDevice.pdf)
* Large scale measurements from actual cell carriers. Zipf-like model to capture application traffic. Markov model to capture internet traffic. 


# Video

#### Three-dimensional absorbing Markov chain model for video streaming over IEEE 802.11 wireless networks
* [link](http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=4711219)
* Summary

#### A two-level Markov model for packet loss in UDP/IP-based real-time video applications targeting residential users
* [link](http://www.sciencedirect.com/science/article/pii/S1389128614002205#)
* Summary

#### A Model for TCP-based Video Streaming
* [link](http://lass.cs.umass.edu/papers/pdf/TR03-TCP.pdf)
* Summary

#### Modeling, Simulation and Analysis of Video Streaming Errors in Wireless Wideband Access Networks
* [link](http://www.springer.com/cda/content/document/cda_downloaddocument/9789400747852-c2.pdf?SGWID=0-0-45-1346475-p174509939)
* 

#### Modeling an Adaptive-Rate Video-Streaming Service Using Markov-Rewards Models
* [link](http://sertel.upc.edu/~maguilar/papers_pdf/qshine04.pdf)
* Summary


# Other

#### An Analytical Model of a BitTorrent Peer 
* [link](http://www.telematica.polito.it/oldsite/courmayeur06/papers/02-A.1.2.pdf)
* Analyzes single peer connection to their 'peer set' (subset of peers which one actually connects to) instead of entire network. Looks only at cooperative peers (those which upload also), called a 'tagged peer'. Gives state transition table for various events like new peers enter, a seed aborts connection, etc.

#### A Markov Model of Server to Client IP traffic in First Person Shooter Games 
* [link](http://researchbank.swinburne.edu.au/vital/access/services/Download/swin:11296/SOURCE1)
* Summary