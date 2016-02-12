# SDNRacer


## Running SDN Racer:

In this section will walk through the process of using SDNRacer to analyze a trace produced by the modified version of STS.

We will pick the POX EEL forwarding application,
`trace_pox_eel_l2_multi-MeshTopology2-steps200` ,  as our showcase example. This particular trace is shown in Table 2 in the paper under "Forwarding -> Linear -> POX EEL".  The same procedure can be used to analyze any other network trace.


First, locating the trace:
We'll assume the traces is saved in the folder: `~/sdnracer-traces/trace_pox_eel_l2_multi-MeshTopology2-steps200/`. The trace folder should contain a file called `hb.json`. This file captures the events in the traces and the HB relations among them.


### Invoking SDNRacer:

We will invoked SDNRacer with it's default arguments,
for more detailed documentation about SDNRacer parameters `` ./sts/happensbefore/hb_graph.py -h``.

`$ ./sts/happensbefore/hb_graph.py ~/sdnracer-traces/trace_pox_eel_l2_multi-MeshTopology2-steps200/hb.json`


The output of this comnmand is as follows:

    $ ./sts/happensbefore/hb_graph.py ~/repos/clean-traces/trace_pox_eel_l2_multi-MeshTopology2-steps200/hb.json
    Read 320 events.
    Added 306 events.
    Total write operations: 20
    Total read operations: 50
    Processing 190 w/w combinations
    Updating has_path path cache...
    10%
    20%
    30%
    40%
    50%
    60%
    70%
    80%
    90%
    100%
    Processing 1000 r/w combinations
    10%
    20%
    30%
    40%
    50%
    60%
    70%
    80%
    90%
    100%
    Updating has_path path cache...
    Couldn't import dot_parser, loading of dot files will not be possible.
    Saving HB graph to: /Users/ahassany/repos/clean-traces/trace_pox_eel_l2_multi-MeshTopology2-steps200/hb.dot
    Storing packet incoherent for 12:34:56:78:01:02->12:34:56:78:02:02 in /Users/ahassany/repos/clean-traces/trace_pox_eel_l2_multi-MeshTopology2-steps200/incoherent_12:34:56:78:01:02_12:34:56:78:02:02_315.dot
    Storing packet incoherent for 12:34:56:78:02:02->12:34:56:78:01:02 in /Users/ahassany/repos/clean-traces/trace_pox_eel_l2_multi-MeshTopology2-steps200/incoherent_12:34:56:78:02:02_12:34:56:78:01:02_363.dot
    Storing packet incoherent for 12:34:56:78:01:02->12:34:56:78:02:02 in /Users/ahassany/repos/clean-traces/trace_pox_eel_l2_multi-MeshTopology2-steps200/incoherent_12:34:56:78:01:02_12:34:56:78:02:02_503.dot
    Storing packet incoherent for 12:34:56:78:02:02->12:34:56:78:01:02 in /Users/ahassany/repos/clean-traces/trace_pox_eel_l2_multi-MeshTopology2-steps200/incoherent_12:34:56:78:02:02_12:34:56:78:01:02_515.dot
    Storing packet incoherent for 12:34:56:78:02:02->12:34:56:78:01:02 in /Users/ahassany/repos/clean-traces/trace_pox_eel_l2_multi-MeshTopology2-steps200/incoherent_12:34:56:78:02:02_12:34:56:78:01:02_672.dot
    Storing packet incoherent for 12:34:56:78:01:02->12:34:56:78:02:02 in /Users/ahassany/repos/clean-traces/trace_pox_eel_l2_multi-MeshTopology2-steps200/incoherent_12:34:56:78:01:02_12:34:56:78:02:02_739.dot
    Storing packet incoherent for 12:34:56:78:02:02->12:34:56:78:01:02 in /Users/ahassany/repos/clean-traces/trace_pox_eel_l2_multi-MeshTopology2-steps200/incoherent_12:34:56:78:02:02_12:34:56:78:01:02_781.dot
    Storing packet incoherent_remaining for 12:34:56:78:01:02->12:34:56:78:02:02 in /Users/ahassany/repos/clean-traces/trace_pox_eel_l2_multi-MeshTopology2-steps200/incoherent_remaining_12:34:56:78:01:02_12:34:56:78:02:02_315.dot
    Storing packet incoherent_remaining for 12:34:56:78:02:02->12:34:56:78:01:02 in /Users/ahassany/repos/clean-traces/trace_pox_eel_l2_multi-MeshTopology2-steps200/incoherent_remaining_12:34:56:78:02:02_12:34:56:78:01:02_363.dot
    Storing packet incoherent_remaining for 12:34:56:78:01:02->12:34:56:78:02:02 in /Users/ahassany/repos/clean-traces/trace_pox_eel_l2_multi-MeshTopology2-steps200/incoherent_remaining_12:34:56:78:01:02_12:34:56:78:02:02_503.dot
    Storing packet incoherent_remaining for 12:34:56:78:02:02->12:34:56:78:01:02 in /Users/ahassany/repos/clean-traces/trace_pox_eel_l2_multi-MeshTopology2-steps200/incoherent_remaining_12:34:56:78:02:02_12:34:56:78:01:02_515.dot
    Storing packet incoherent_remaining for 12:34:56:78:02:02->12:34:56:78:01:02 in /Users/ahassany/repos/clean-traces/trace_pox_eel_l2_multi-MeshTopology2-steps200/incoherent_remaining_12:34:56:78:02:02_12:34:56:78:01:02_781.dot
    Storing packet entry for 12:34:56:78:02:02->12:34:56:78:01:02 in /Users/ahassany/repos/clean-traces/trace_pox_eel_l2_multi-MeshTopology2-steps200/entry_12:34:56:78:02:02_12:34:56:78:01:02_672.dot
    Storing packet entry for 12:34:56:78:01:02->12:34:56:78:02:02 in /Users/ahassany/repos/clean-traces/trace_pox_eel_l2_multi-MeshTopology2-steps200/entry_12:34:56:78:01:02_12:34:56:78:02:02_739.dot
    Saving all races graph in just_races.dot
    
    ######## Update isolation violations ########
    V1:React to event 121, OFPT_PACKET_IN
      Eventing racing: [130, 143]
    V2:Practive version 0
      Eventing racing: [91, 97]
    
    
    ########## Summary ###########
    * Race analysis *
      Total number of events in the trace: 306
      Total number of events with read operations: 50
      Total number of events with write operations: 20
      Total number of events with read or write operations: 70
      Total number of observed races without any filters: 405
      Total number of commuting races: 235
      Total number of races filtered by Time HB edges: 159
      Total number of races covered by data dependency: 0
      Remaining number of races after applying all enabled filters: 11 (2.72%)
    
    
    
    * Properties analysis *
      Number of observed network updates: 30
      Number of update isolation violations: 1
    
      Total number of packets in the traces: 20
      Number of packet coherence violations: 7
      Number of packet coherence violations filtered due covered races:  0
      Number of packet coherence but only on the first switch in the update:  2
      Number of packet coherence violations after filtering covered races:  5
    * Timing information *
      Done. Time elapsed: 1.08230495453 s
      load_trace: 0.0766539573669 s
      detect_races: 0.0494561195374 s
      extract_traces_time: 0.0124700069427 s
      find_reactive_cmds_time: 0.00062894821167 s
      find_proactive_cmds_time: 0.0130178928375 s
      find_covered_races_time: 1.19209289551e-06 s
      per_packet_inconsistent_time: 0.000959873199463 s
      find_inconsistent_update_time: 4.91142272949e-05 s
      

## Analyzing SDNRacer output
As we can observe from the output, this trace has 306 events, of which 50 contain read operations and 20 contains write operations. By just using the HB model described in Section 4 in the paper, SDNRacer reports 405 races. By applying commute filter, SDNRacer filters 235 out of the 405 races.

The time-based HB relation, filters 159 races. After applying all the filters, SDNRacer report 7 races the developer. SDNRacer saves the races at ``just_races.dot``.


The entire HB Graph is saved in ``hb.dot``, however, this file is too large to visualize.
For ease of analysis, SDNRacer extracts the important information from the graph and save them in different files:

* Each packet trace, as defined in Section 6.2 in the paper, is extracted and saved in a file called ``trace_{SRC_MAC_ADDR}:{DST_MAC_ADDR}.dot`` 
* Packets that violated packet coherence property are saved in a file called ``race_{SRC_MAC_ADDR}:{DST_MAC_ADDR}.dot`` 
* Update isolation violations: SDNRacer prints each pair of versions unisolated, and the specific events in the race.


## How SDNRacer Works
In this section briefly link the important aspects of the paper to our implementation.


### How is the HB model is loaded
Each line in ``hb.json`` ccontains an event captured while running STS.
SDNRacer will load the trace using ``def load_trace(self, filename`` defined in ``hb_graph.py``
and add each event to a graph of HB relations. Each node in the graph is an event (as defined in section 3 in the paper) while each edge is an HB relation between two events.

SDNRacer skips irrelevant messages, such as the handshake messages between the controller and the switches. These messages are defined in ``SKIP_MSGS`` in ``hb_graph.py``. Thus in our example, SDNRacer reads 320 events but only add 306 to the HB graph.


### Race Detector
After loading the graph of HB relations, SDNRacer invokes the ``RaceDetector``
module (see ``./sts/happensbefore/hb_race_detector.py``. The method ``detect_ww_races`` will search the list of events loaded from the trace and report any two races that don't have HB relations nor they commute as a possible race.
The same for ``detect_rw_races``, but for read/write events.

### Commutativity Specification
This functionality is implemented in ``./sts/happensbefore/hb_race_detector.py`` and invoked
by the ``RaceDetector`` to check if two events commute or not. See Section 5 in the paper for the commutativity specifications.


### Extracting Packet Traces
In order to check packet coherence property, SDNRacer need to extract the packet traces out of the entire network trace. This is defined in Section 6.3 in the paper and implemented in ``def extract_traces(self, g)``.

### Checking Packet Coherence
Packet Coherence property is implemented in ``find_per_packet_inconsistent`` in ``hb_graph.py``.


## Manually Installing SDNRacer.

    $ git clone git://github.com/jmiserez/sts.git
    $ cd sts
    $ git submodule update --init --recursive
    $ ./tools/install_hassel_python.sh



## Reproducing Paper Results

In order to simplify running SDNRacer on the 29 traces used in our paper, we wrote a simple script to run SDNRacer on all of them.

In the traces directory run ``./run_paper_results.sh`` to invoke all these scripts.
The scripts will do the following:
* Load the names of traces used in our expirements from ``scripts/traces.sh``
* For each trace invoke SDNRacer with all the possible time delta values for the time HB relations, 0..10, and no time filter.
* Then it will collect the results from all the runs and produce the results in Table 2 in the paper. These results are saved in ``data/races_table.csv``.
* Plot the figures in the paper, saved in ``figures/*.pdf`` 
