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
* Load the names of traces used in our excitements from ``scripts/traces.sh``
* For each trace invoke SDNRacer with all the possible time delta values for the time HB relations, 0..10, and no time filter.
* Then it will collect the results from all the runs for all the delta values for the Time-based HB edges and save it in ``data/races_table.csv``.
* For simplicity, we extract the data for time-delta value =2 and save it in ``data/total_table.csv``. This file is Table 2 in our paper.
* Plot the figures in the paper, saved in ``figures/*.pdf`` 



### Reading the results

The main results, reported in Table 2 in the paper, are saved to ``data/total_table.csv``. This file contains a little more details than presented in our paper. Particularly, is shows the exact number of covered races, while in the paper we just state the best case at the end of Section 8.2 (2.4% for ONOS forwarding application on Single- Topology). Also, it shows the false-positive packet coherence violations due to covered races. While this filter makes our results slightly better, but due space limitations and the marginal gain of this filter, we reported these as packet coherence violations.


| App            | Topology | Controller    | Events | Writes | Reads | Races   | Commute | Time  | Covered | Remaining    | Versions | Not Isolated | Pkts | Racing Pkts | Covered | 1st Switch | Incoh. | 
|----------------|----------|---------------|--------|--------|-------|---------|---------|-------|---------|--------------|----------|--------------|------|-------------|---------|------------|--------| 
| LearningSwitch | Single   | POX EEL       | 193    | 7      | 42    | 294     | 218     | 66    | 0       | 10 (3.40%)   | 6        | 0            | 42   | 10          | 0       | 10         | 0      | 
| LearningSwitch | Single   | Floodlight    | 314    | 7      | 70    | 494     | 223     | 227   | 0       | 44 (8.91%)   | 5        | 0            | 70   | 18          | 0       | 18         | 0      | 
| LearningSwitch | Linear   | POX EEL       | 274    | 16     | 66    | 532     | 387     | 121   | 0       | 24 (4.51%)   | 18       | 0            | 34   | 11          | 0       | 6          | 5      | 
| LearningSwitch | Linear   | Floodlight    | 233    | 6      | 66    | 190     | 64      | 125   | 0       | 1 (0.53%)    | 5        | 0            | 33   | 1           | 0       | 1          | 0      | 
| LearningSwitch | BinTree  | POX EEL       | 4033   | 487    | 663   | 62066   | 61337   | 664   | 0       | 65 (0.10%)   | 402      | 0            | 190  | 28          | 0       | 10         | 18     | 
| LearningSwitch | BinTree  | Floodlight    | 9320   | 1251   | 904   | 275246  | 270207  | 4737  | 0       | 302 (0.11%)  | 1156     | 30           | 223  | 119         | 0       | 47         | 72     | 
| Forwarding     | Single   | POX Angler    | 106    | 4      | 16    | 61      | 33      | 21    | 0       | 7 (11.48%)   | 12       | 0            | 16   | 7           | 0       | 7          | 0      | 
| Forwarding     | Single   | POX EEL       | 145    | 8      | 19    | 109     | 84      | 24    | 0       | 1 (0.92%)    | 13       | 0            | 17   | 1           | 0       | 1          | 0      | 
| Forwarding     | Single   | POX EEL Fixed | 184    | 8      | 29    | 189     | 145     | 42    | 1       | 1 (0.53%)    | 14       | 0            | 26   | 2           | 1       | 1          | 0      | 
| Forwarding     | Single   | ONOS          | 476    | 18     | 71    | 1336    | 1163    | 127   | 32      | 14 (1.05%)   | 5        | 0            | 73   | 27          | 22      | 5          | 0      | 
| Forwarding     | Single   | Floodlight    | 97     | 3      | 13    | 35      | 13      | 14    | 0       | 8 (22.86%)   | 5        | 0            | 13   | 8           | 0       | 8          | 0      | 
| Forwarding     | Linear   | POX Angler    | 248    | 13     | 48    | 323     | 116     | 191   | 4       | 12 (3.72%)   | 31       | 1            | 20   | 6           | 1       | 0          | 5      | 
| Forwarding     | Linear   | POX EEL       | 306    | 20     | 50    | 405     | 235     | 159   | 4       | 7 (1.73%)    | 30       | 1            | 20   | 7           | 2       | 0          | 5      | 
| Forwarding     | Linear   | POX EEL Fixed | 303    | 16     | 51    | 276     | 206     | 62    | 4       | 4 (1.45%)    | 30       | 0            | 20   | 3           | 3       | 0          | 0      | 
| Forwarding     | Linear   | ONOS          | 880    | 44     | 181   | 4059    | 3781    | 228   | 1       | 49 (1.21%)   | 11       | 0            | 76   | 19          | 0       | 4          | 15     | 
| Forwarding     | Linear   | Floodlight    | 180    | 6      | 36    | 104     | 46      | 45    | 0       | 13 (12.50%)  | 5        | 0            | 14   | 5           | 0       | 0          | 5      | 
| Forwarding     | BinTree  | POX Angler    | 2106   | 286    | 359   | 20447   | 13179   | 6988  | 8       | 272 (1.33%)  | 127      | 4            | 77   | 43          | 0       | 1          | 42     | 
| Forwarding     | BinTree  | POX EEL       | 4362   | 504    | 453   | 34385   | 27956   | 6201  | 9       | 219 (0.64%)  | 139      | 3            | 86   | 59          | 0       | 1          | 58     | 
| Forwarding     | BinTree  | POX EEL Fixed | 4283   | 467    | 413   | 12509   | 12238   | 242   | 5       | 24 (0.19%)   | 148      | 0            | 92   | 61          | 1       | 6          | 54     | 
| Forwarding     | BinTree  | ONOS          | 8031   | 1492   | 920   | 236429  | 233578  | 2598  | 14      | 239 (0.10%)  | 39       | 0            | 131  | 66          | 1       | 17         | 48     | 
| Forwarding     | BinTree  | Floodlight    | 1886   | 203    | 323   | 12293   | 11766   | 317   | 1       | 209 (1.70%)  | 71       | 0            | 76   | 57          | 1       | 4          | 52     | 
| CircuitPusher  | Single   | Floodlight    | 218    | 25     | 41    | 1301    | 1040    | 218   | 0       | 43 (3.31%)   | 8        | 1            | 41   | 35          | 0       | 35         | 0      | 
| CircuitPusher  | Linear   | Floodlight    | 327    | 42     | 74    | 1933    | 1581    | 287   | 0       | 65 (3.36%)   | 10       | 1            | 38   | 34          | 0       | 13         | 21     | 
| CircuitPusher  | BinTree  | Floodlight    | 1200   | 144    | 227   | 6156    | 5605    | 507   | 0       | 44 (0.71%)   | 14       | 3            | 142  | 10          | 0       | 4          | 6      | 
| Firewall       | Single   | Floodlight    | 190    | 3      | 36    | 104     | 35      | 62    | 1       | 6 (5.77%)    | 5        | 0            | 36   | 7           | 1       | 6          | 0      | 
| Firewall       | Linear   | Floodlight    | 221    | 6      | 48    | 139     | 56      | 69    | 0       | 14 (10.07%)  | 6        | 0            | 21   | 6           | 0       | 0          | 6      | 
| Firewall       | BinTree  | Floodlight    | 841    | 52     | 170   | 1384    | 1090    | 228   | 0       | 66 (4.77%)   | 25       | 0            | 74   | 20          | 0       | 10         | 10     | 
| LoadBalancer   | Single4  | Floodlight    | 3889   | 822    | 476   | 703864  | 685158  | 16492 | 0       | 2214 (0.31%) | 449      | 79           | 77   | 22          | 0       | 22         | 0      | 
| LoadBalancer   | Linear4  | Floodlight    | 5474   | 1036   | 735   | 319121  | 314091  | 4303  | 0       | 727 (0.23%)  | 450      | 53           | 89   | 43          | 0       | 1          | 42     | 
| LoadBalancer   | BinTree  | Floodlight    | 24612  | 6213   | 2163  | 4705379 | 4642118 | 62031 | 0       | 1230 (0.03%) | 1419     | 183          | 226  | 101         | 0       | 4          | 97     | 
