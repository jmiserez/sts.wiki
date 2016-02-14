**TODO**: Generate a web page from this and host it. 

**TODO**: Check/update all links and script paths.

**TODO**: Remove all TODOs once done!

**TODO**: Set Firefox homepage in VM to where this is hosted.

**TODO**: Update link to VM image.

**TODO**: Update links to zip files.

**TODO**: VM: Put links on the desktop to the necessary scripts.


# Artifact for PLDI '16 paper #274: SDNRacer: Concurrency Analysis for Software-Defined Networks

Downloads: the [artifact VM](http://s3.miserez.org/sdnracer-pldi/sdnracer-vm.ova), the [paper](http://s3.miserez.org/sdnracer-pldi/pldi16-paper274.pdf).

Note: The tool is now called SDNRacer.
___

## Artifact contents

- A VM in OVA 2.0 format, suitable for use with VirtualBox. Username/password are both "sdnracer". Information on how the VM was setup is provided at the end of this document.
- STS/SDNRacer (`hb_graph.py`), including all source code.
- All traces, configurations, and scripts used to generate the results from the paper.
- A script to easily reproduce all results from Table 2 and the figures in the paper (runtime ~3 hours).
- Instrumented versions of POX and Floodlight controllers, and scripts to generate new traces that use these controllers.

## Components we did not include in the artifact

- All graphs generated for each trace by SDNRacer, due to the large number of files. Graphs can still be generated for individual traces using the scripts provided (see below).
- An ONOS installation and thus the ability to generate new ONOS traces, due to the number of manual steps required for capturing. However, all traces generated using ONOS are provided and can be analyzed.

___

## Quick Start: Using the tool

- Setup the VM, user/pass is "sdnracer".
- On the desktop of the VM, there are a number of howto scripts that explain different scenarios:
  - `01_howto_run_sdnracer_on_a_single_trace.sh` invokes SDNRacer to analyze one of the provided traces.
  - `02_howto_reproduce_all_paper_results.sh` reproduces the numbers from table 2 in the paper.
  - `03_howto_generate_a_new_random_trace.sh` generates a new random trace using our instrumented version of STS and an instrumented controller.

# SDNRacer

In only few years, Software-Defined Networking (SDN) has managed to impose itself as the new way to design and operate computer networks. While the premises of SDN are simple, realizing this vision relies on the ability of developers to build highly sophisticated and reliable SDN control software operating on top of a network: a highly asynchronous and distributed environment. Building such highly asynchronous programs is known to be a very difficult problem due to inadvertently introducing harmful errors. In particular, concurrency violations are an important source of bugs in SDNs, often leading to policy or invariant violations such as blackholes, forwarding loops or non-deterministic forwarding.

We present SDNRacer, the first comprehensive dynamic and controller-agnostic concurrency analyzer for production-grade SDNs aimed to discover concurrency violation that are notoriously difficult to avoid, detect and debug. SDNRacer checks for a variety of errors including: (high-level) data races, per-packet consistency, and update consistency. In this tutorial we provide an overview of concurrency errors that can arise in SDNs and how to use the SDNRacer tool to detect them. The tutorial is organized as follows:

* SDN concurrency overview
* Step-by-step guide to running SDNRacer
* How SDNRacer works
* SDNRacer implementation details

Further, we provide all the necessary information required to replicate the results and experiments that analyze 5 different SDN applications as presented in El-Hassany et al. []

## Running SDN Racer:

In this section will walk through the process of using SDNRacer to analyze a trace produced by the modified version of STS. We start with a brief overview of the application we used to demonstrate SDNRacer capabilities, and then we show how to run SDNRacer to analyze the trace produced by this application, and we give an overview of the output produced by SDNRacer. Finally, we show how the controller developer will use this analysis to fix consistency related bugs.


We picked the POX EEL forwarding application,
`trace_pox_eel_l2_multi-MeshTopology2-steps200` ,  as our showcase example. This particular trace is shown in Table 2 in the paper under "Forwarding -> Linear -> POX EEL".  The same procedure can be used to analyze any other network trace.


### Brief Overview of the Forwarding Application
The Forwarding application is essentially an optimized learning switch application. The Forwarding application does two primary jobs (i) proactively learn the topology of the network and (ii) reactively install forwarding rules for hosts trying to communicate over the network.

POX is shipped with an implementation of the Forwarding application, called ``l2_multi``. This application takes advantage of the OpenFlow discovery module; which discovers the topology of the network using Link Layer Discovery Protocol (LLDP). The Discovery module injects LLDP packets regularly in the data-plane to discover the topology of the network -- the topology is represented as a graph in the controller. However, LLDP is designed to discover switches and links between them, but not end hosts connected the network. The Forwarding application only learns about end hosts when the host first sends a packet to the network. Then ``l2_multi`` records the location of the host, location is the switch and switch port, in the graph. If an end host is trying to communicate to a host that has not been discovered yet, ``l2_multi`` will flood the network until it is found. If the controller already learned the location of the packet destination, it installs the entire forwarding path for the packet before sending it back to the original switch. When the network changes, for instance, a new link is discovered, the forwarding application will delete all the previously installed rules and recomputes the network paths.

For this example, we will run the Forwarding application on top of a simple network topology with two switches and two hosts. This particular traces is located at ``traces/trace_pox_eel_l2_multi-MeshTopology2-steps200/``. The trace folder should contain a file called ``hb.json``. This file captures the events in the traces and the HB relations among them.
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
      
## Overview of SDNRacer output
As we can observe from the output, this trace has 306 events, of which 50 contain read operations and 20 contains write operations. By just using the HB model described in Section 4 in the paper, SDNRacer reports 405 races. By applying commute filter, SDNRacer filters 235 out of the 405 races.

The time-based HB relation, filters 159 races. After applying all the filters, SDNRacer report 7 races the developer. SDNRacer saves the races at ``just_races.dot``.


The entire HB Graph is saved in ``hb.dot``, however, this file is too large to visualize.
For ease of analysis, SDNRacer extracts the important information from the graph and save them in different files:

* Each packet trace, as defined in Section 6.2 in the paper, is extracted and saved in a file called ``trace_{SRC_MAC_ADDR}:{DST_MAC_ADDR}.dot`` 
* Packets that violated packet coherence property are saved in a file called ``race_{SRC_MAC_ADDR}:{DST_MAC_ADDR}.dot`` 
* Update isolation violations: SDNRacer prints each pair of versions unisolated, and the specific events in the race.


## Analyzing SDNRacer output
In this section, we walk through how a developer will exam the races and the properties violation reported by SDNRacer.

### Update isolation property
[[images/isolation_violation.png]]

In this trace, SDNRacer reports on update isolation violation. A visualization of this violation is reported at ``isolation_violation_0.dot``. If the developer examines the graph in the file, he/she will quickly observe that the race is between a reactive version, to LLDP packet, and proactive version, to install rules to ask switches to send LLDP packets to the controller.  This bug is reported as "Violation#2" in our paper.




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

## Reproducing Paper Results

A virtual machine is provided, with everything installed that is needed to reproduce the results. The VM is provided in OVF 2.0 format and can be downloaded from http://s3.miserez.org/sdnracer/sdnracer-pldi.ova. Importing the VM was tested with VirtualBox. Username and password are both "sdnracer" (without quotes).

In order to simplify running SDNRacer on the 29 traces used in our paper, we wrote a simple script to run SDNRacer on all of them. This will take around 3 hours to complete.

In the traces directory (``cd ~/Desktop/sdnracer/sdnracer-traces-artifact``) run ``./scripts/run_paper_results.sh --sts ../sts/`` to invoke all these scripts.
The scripts will do the following:
* Load the names of traces used in our excitements from ``scripts/traces.sh``
* For each trace invoke SDNRacer with all the possible time delta values for the time HB relations, 0..10, and no time filter.
* Then it will collect the results from all the runs for all the delta values for the Time-based HB edges and save it in ``data/races_table.csv``.
* For simplicity, we extract the data for time-delta value =2 and save it in ``data/total_table.csv``. This file is Table 2 in our paper.
* Plot the figures in the paper, saved in ``figures/*.pdf`` 

### Reading the results

The main results, reported in Table 2 in the paper, are saved to ``data/total_table.csv``. This file contains a little more details than presented in our paper. Particularly, is shows the exact number of covered races, while in the paper we just state the best case at the end of Section 8.2 (2.4% for ONOS forwarding application on Single- Topology). Also, it shows the false-positive packet coherence violations due to covered races. While this filter makes our results slightly better, but due space limitations and the marginal gain of this filter, we reported these as packet coherence violations.


| <sup> App            <sup/> | <sup> Topology <sup/> | <sup> Controller    <sup/> | <sup> Events <sup/> | <sup> Writes <sup/> | <sup> Reads <sup/> | <sup> Races   <sup/> | <sup> Commute <sup/> | <sup> Time  <sup/> | <sup> Covered <sup/> | <sup> Remaining Races    <sup/> | <sup> Versions <sup/> | <sup> Incon. Upd. <sup/> | <sup> Pkts <sup/> | <sup> Racing Pkts <sup/> | <sup> Covered <sup/> | <sup> 1st Switch <sup/> | <sup> Incoh. |
|-----------------------------|-----------------------|----------------------------|---------------------|---------------------|--------------------|----------------------|----------------------|--------------------|----------------------|---------------------------|-----------------------|--------------------------|-------------------|--------------------------|----------------------|-------------------------|--------------|
| <sup> LearningSwitch <sup/> | <sup> Single   <sup/> | <sup> POX EEL       <sup/> | <sup> 193    <sup/> | <sup> 7      <sup/> | <sup> 42    <sup/> | <sup> 294     <sup/> | <sup> 218     <sup/> | <sup> 66    <sup/> | <sup> 0       <sup/> | <sup> 10 (3.40%)   <sup/> | <sup> 6        <sup/> | <sup> 0           <sup/> | <sup> 42   <sup/> | <sup> 10          <sup/> | <sup> 0       <sup/> | <sup> 10         <sup/> | <sup> 0      |
| <sup> LearningSwitch <sup/> | <sup> Single   <sup/> | <sup> Floodlight    <sup/> | <sup> 314    <sup/> | <sup> 7      <sup/> | <sup> 70    <sup/> | <sup> 494     <sup/> | <sup> 223     <sup/> | <sup> 227   <sup/> | <sup> 0       <sup/> | <sup> 44 (8.91%)   <sup/> | <sup> 5        <sup/> | <sup> 0           <sup/> | <sup> 70   <sup/> | <sup> 18          <sup/> | <sup> 0       <sup/> | <sup> 18         <sup/> | <sup> 0      |
| <sup> LearningSwitch <sup/> | <sup> Linear   <sup/> | <sup> POX EEL       <sup/> | <sup> 274    <sup/> | <sup> 16     <sup/> | <sup> 66    <sup/> | <sup> 532     <sup/> | <sup> 387     <sup/> | <sup> 121   <sup/> | <sup> 0       <sup/> | <sup> 24 (4.51%)   <sup/> | <sup> 18       <sup/> | <sup> 0           <sup/> | <sup> 34   <sup/> | <sup> 11          <sup/> | <sup> 0       <sup/> | <sup> 6          <sup/> | <sup> 5      |
| <sup> LearningSwitch <sup/> | <sup> Linear   <sup/> | <sup> Floodlight    <sup/> | <sup> 233    <sup/> | <sup> 6      <sup/> | <sup> 66    <sup/> | <sup> 190     <sup/> | <sup> 64      <sup/> | <sup> 125   <sup/> | <sup> 0       <sup/> | <sup> 1 (0.53%)    <sup/> | <sup> 5        <sup/> | <sup> 0           <sup/> | <sup> 33   <sup/> | <sup> 1           <sup/> | <sup> 0       <sup/> | <sup> 1          <sup/> | <sup> 0      |
| <sup> LearningSwitch <sup/> | <sup> BinTree  <sup/> | <sup> POX EEL       <sup/> | <sup> 4033   <sup/> | <sup> 487    <sup/> | <sup> 663   <sup/> | <sup> 62066   <sup/> | <sup> 61337   <sup/> | <sup> 664   <sup/> | <sup> 0       <sup/> | <sup> 65 (0.10%)   <sup/> | <sup> 402      <sup/> | <sup> 0           <sup/> | <sup> 190  <sup/> | <sup> 28          <sup/> | <sup> 0       <sup/> | <sup> 10         <sup/> | <sup> 18     |
| <sup> LearningSwitch <sup/> | <sup> BinTree  <sup/> | <sup> Floodlight    <sup/> | <sup> 9320   <sup/> | <sup> 1251   <sup/> | <sup> 904   <sup/> | <sup> 275246  <sup/> | <sup> 270207  <sup/> | <sup> 4737  <sup/> | <sup> 0       <sup/> | <sup> 302 (0.11%)  <sup/> | <sup> 1156     <sup/> | <sup> 30          <sup/> | <sup> 223  <sup/> | <sup> 119         <sup/> | <sup> 0       <sup/> | <sup> 47         <sup/> | <sup> 72     |
| <sup> Forwarding     <sup/> | <sup> Single   <sup/> | <sup> POX Angler    <sup/> | <sup> 106    <sup/> | <sup> 4      <sup/> | <sup> 16    <sup/> | <sup> 61      <sup/> | <sup> 33      <sup/> | <sup> 21    <sup/> | <sup> 0       <sup/> | <sup> 7 (11.48%)   <sup/> | <sup> 12       <sup/> | <sup> 0           <sup/> | <sup> 16   <sup/> | <sup> 7           <sup/> | <sup> 0       <sup/> | <sup> 7          <sup/> | <sup> 0      |
| <sup> Forwarding     <sup/> | <sup> Single   <sup/> | <sup> POX EEL       <sup/> | <sup> 145    <sup/> | <sup> 8      <sup/> | <sup> 19    <sup/> | <sup> 109     <sup/> | <sup> 84      <sup/> | <sup> 24    <sup/> | <sup> 0       <sup/> | <sup> 1 (0.92%)    <sup/> | <sup> 13       <sup/> | <sup> 0           <sup/> | <sup> 17   <sup/> | <sup> 1           <sup/> | <sup> 0       <sup/> | <sup> 1          <sup/> | <sup> 0      |
| <sup> Forwarding     <sup/> | <sup> Single   <sup/> | <sup> POX EEL Fixed <sup/> | <sup> 184    <sup/> | <sup> 8      <sup/> | <sup> 29    <sup/> | <sup> 189     <sup/> | <sup> 145     <sup/> | <sup> 42    <sup/> | <sup> 1       <sup/> | <sup> 1 (0.53%)    <sup/> | <sup> 14       <sup/> | <sup> 0           <sup/> | <sup> 26   <sup/> | <sup> 2           <sup/> | <sup> 1       <sup/> | <sup> 1          <sup/> | <sup> 0      |
| <sup> Forwarding     <sup/> | <sup> Single   <sup/> | <sup> ONOS          <sup/> | <sup> 476    <sup/> | <sup> 18     <sup/> | <sup> 71    <sup/> | <sup> 1336    <sup/> | <sup> 1163    <sup/> | <sup> 127   <sup/> | <sup> 32      <sup/> | <sup> 14 (1.05%)   <sup/> | <sup> 5        <sup/> | <sup> 0           <sup/> | <sup> 73   <sup/> | <sup> 27          <sup/> | <sup> 22      <sup/> | <sup> 5          <sup/> | <sup> 0      |
| <sup> Forwarding     <sup/> | <sup> Single   <sup/> | <sup> Floodlight    <sup/> | <sup> 97     <sup/> | <sup> 3      <sup/> | <sup> 13    <sup/> | <sup> 35      <sup/> | <sup> 13      <sup/> | <sup> 14    <sup/> | <sup> 0       <sup/> | <sup> 8 (22.86%)   <sup/> | <sup> 5        <sup/> | <sup> 0           <sup/> | <sup> 13   <sup/> | <sup> 8           <sup/> | <sup> 0       <sup/> | <sup> 8          <sup/> | <sup> 0      |
| <sup> Forwarding     <sup/> | <sup> Linear   <sup/> | <sup> POX Angler    <sup/> | <sup> 248    <sup/> | <sup> 13     <sup/> | <sup> 48    <sup/> | <sup> 323     <sup/> | <sup> 116     <sup/> | <sup> 191   <sup/> | <sup> 4       <sup/> | <sup> 12 (3.72%)   <sup/> | <sup> 31       <sup/> | <sup> 1           <sup/> | <sup> 20   <sup/> | <sup> 6           <sup/> | <sup> 1       <sup/> | <sup> 0          <sup/> | <sup> 5      |
| <sup> Forwarding     <sup/> | <sup> Linear   <sup/> | <sup> POX EEL       <sup/> | <sup> 306    <sup/> | <sup> 20     <sup/> | <sup> 50    <sup/> | <sup> 405     <sup/> | <sup> 235     <sup/> | <sup> 159   <sup/> | <sup> 4       <sup/> | <sup> 7 (1.73%)    <sup/> | <sup> 30       <sup/> | <sup> 1           <sup/> | <sup> 20   <sup/> | <sup> 7           <sup/> | <sup> 2       <sup/> | <sup> 0          <sup/> | <sup> 5      |
| <sup> Forwarding     <sup/> | <sup> Linear   <sup/> | <sup> POX EEL Fixed <sup/> | <sup> 303    <sup/> | <sup> 16     <sup/> | <sup> 51    <sup/> | <sup> 276     <sup/> | <sup> 206     <sup/> | <sup> 62    <sup/> | <sup> 4       <sup/> | <sup> 4 (1.45%)    <sup/> | <sup> 30       <sup/> | <sup> 0           <sup/> | <sup> 20   <sup/> | <sup> 3           <sup/> | <sup> 3       <sup/> | <sup> 0          <sup/> | <sup> 0      |
| <sup> Forwarding     <sup/> | <sup> Linear   <sup/> | <sup> ONOS          <sup/> | <sup> 880    <sup/> | <sup> 44     <sup/> | <sup> 181   <sup/> | <sup> 4059    <sup/> | <sup> 3781    <sup/> | <sup> 228   <sup/> | <sup> 1       <sup/> | <sup> 49 (1.21%)   <sup/> | <sup> 11       <sup/> | <sup> 0           <sup/> | <sup> 76   <sup/> | <sup> 19          <sup/> | <sup> 0       <sup/> | <sup> 4          <sup/> | <sup> 15     |
| <sup> Forwarding     <sup/> | <sup> Linear   <sup/> | <sup> Floodlight    <sup/> | <sup> 180    <sup/> | <sup> 6      <sup/> | <sup> 36    <sup/> | <sup> 104     <sup/> | <sup> 46      <sup/> | <sup> 45    <sup/> | <sup> 0       <sup/> | <sup> 13 (12.50%)  <sup/> | <sup> 5        <sup/> | <sup> 0           <sup/> | <sup> 14   <sup/> | <sup> 5           <sup/> | <sup> 0       <sup/> | <sup> 0          <sup/> | <sup> 5      |
| <sup> Forwarding     <sup/> | <sup> BinTree  <sup/> | <sup> POX Angler    <sup/> | <sup> 2106   <sup/> | <sup> 286    <sup/> | <sup> 359   <sup/> | <sup> 20447   <sup/> | <sup> 13179   <sup/> | <sup> 6988  <sup/> | <sup> 8       <sup/> | <sup> 272 (1.33%)  <sup/> | <sup> 127      <sup/> | <sup> 4           <sup/> | <sup> 77   <sup/> | <sup> 43          <sup/> | <sup> 0       <sup/> | <sup> 1          <sup/> | <sup> 42     |
| <sup> Forwarding     <sup/> | <sup> BinTree  <sup/> | <sup> POX EEL       <sup/> | <sup> 4362   <sup/> | <sup> 504    <sup/> | <sup> 453   <sup/> | <sup> 34385   <sup/> | <sup> 27956   <sup/> | <sup> 6201  <sup/> | <sup> 9       <sup/> | <sup> 219 (0.64%)  <sup/> | <sup> 139      <sup/> | <sup> 3           <sup/> | <sup> 86   <sup/> | <sup> 59          <sup/> | <sup> 0       <sup/> | <sup> 1          <sup/> | <sup> 58     |
| <sup> Forwarding     <sup/> | <sup> BinTree  <sup/> | <sup> POX EEL Fixed <sup/> | <sup> 4283   <sup/> | <sup> 467    <sup/> | <sup> 413   <sup/> | <sup> 12509   <sup/> | <sup> 12238   <sup/> | <sup> 242   <sup/> | <sup> 5       <sup/> | <sup> 24 (0.19%)   <sup/> | <sup> 148      <sup/> | <sup> 0           <sup/> | <sup> 92   <sup/> | <sup> 61          <sup/> | <sup> 1       <sup/> | <sup> 6          <sup/> | <sup> 54     |
| <sup> Forwarding     <sup/> | <sup> BinTree  <sup/> | <sup> ONOS          <sup/> | <sup> 8031   <sup/> | <sup> 1492   <sup/> | <sup> 920   <sup/> | <sup> 236429  <sup/> | <sup> 233578  <sup/> | <sup> 2598  <sup/> | <sup> 14      <sup/> | <sup> 239 (0.10%)  <sup/> | <sup> 39       <sup/> | <sup> 0           <sup/> | <sup> 131  <sup/> | <sup> 66          <sup/> | <sup> 1       <sup/> | <sup> 17         <sup/> | <sup> 48     |
| <sup> Forwarding     <sup/> | <sup> BinTree  <sup/> | <sup> Floodlight    <sup/> | <sup> 1886   <sup/> | <sup> 203    <sup/> | <sup> 323   <sup/> | <sup> 12293   <sup/> | <sup> 11766   <sup/> | <sup> 317   <sup/> | <sup> 1       <sup/> | <sup> 209 (1.70%)  <sup/> | <sup> 71       <sup/> | <sup> 0           <sup/> | <sup> 76   <sup/> | <sup> 57          <sup/> | <sup> 1       <sup/> | <sup> 4          <sup/> | <sup> 52     |
| <sup> CircuitPusher  <sup/> | <sup> Single   <sup/> | <sup> Floodlight    <sup/> | <sup> 218    <sup/> | <sup> 25     <sup/> | <sup> 41    <sup/> | <sup> 1301    <sup/> | <sup> 1040    <sup/> | <sup> 218   <sup/> | <sup> 0       <sup/> | <sup> 43 (3.31%)   <sup/> | <sup> 8        <sup/> | <sup> 1           <sup/> | <sup> 41   <sup/> | <sup> 35          <sup/> | <sup> 0       <sup/> | <sup> 35         <sup/> | <sup> 0      |
| <sup> CircuitPusher  <sup/> | <sup> Linear   <sup/> | <sup> Floodlight    <sup/> | <sup> 327    <sup/> | <sup> 42     <sup/> | <sup> 74    <sup/> | <sup> 1933    <sup/> | <sup> 1581    <sup/> | <sup> 287   <sup/> | <sup> 0       <sup/> | <sup> 65 (3.36%)   <sup/> | <sup> 10       <sup/> | <sup> 1           <sup/> | <sup> 38   <sup/> | <sup> 34          <sup/> | <sup> 0       <sup/> | <sup> 13         <sup/> | <sup> 21     |
| <sup> CircuitPusher  <sup/> | <sup> BinTree  <sup/> | <sup> Floodlight    <sup/> | <sup> 1200   <sup/> | <sup> 144    <sup/> | <sup> 227   <sup/> | <sup> 6156    <sup/> | <sup> 5605    <sup/> | <sup> 507   <sup/> | <sup> 0       <sup/> | <sup> 44 (0.71%)   <sup/> | <sup> 14       <sup/> | <sup> 3           <sup/> | <sup> 142  <sup/> | <sup> 10          <sup/> | <sup> 0       <sup/> | <sup> 4          <sup/> | <sup> 6      |
| <sup> Firewall       <sup/> | <sup> Single   <sup/> | <sup> Floodlight    <sup/> | <sup> 190    <sup/> | <sup> 3      <sup/> | <sup> 36    <sup/> | <sup> 104     <sup/> | <sup> 35      <sup/> | <sup> 62    <sup/> | <sup> 1       <sup/> | <sup> 6 (5.77%)    <sup/> | <sup> 5        <sup/> | <sup> 0           <sup/> | <sup> 36   <sup/> | <sup> 7           <sup/> | <sup> 1       <sup/> | <sup> 6          <sup/> | <sup> 0      |
| <sup> Firewall       <sup/> | <sup> Linear   <sup/> | <sup> Floodlight    <sup/> | <sup> 221    <sup/> | <sup> 6      <sup/> | <sup> 48    <sup/> | <sup> 139     <sup/> | <sup> 56      <sup/> | <sup> 69    <sup/> | <sup> 0       <sup/> | <sup> 14 (10.07%)  <sup/> | <sup> 6        <sup/> | <sup> 0           <sup/> | <sup> 21   <sup/> | <sup> 6           <sup/> | <sup> 0       <sup/> | <sup> 0          <sup/> | <sup> 6      |
| <sup> Firewall       <sup/> | <sup> BinTree  <sup/> | <sup> Floodlight    <sup/> | <sup> 841    <sup/> | <sup> 52     <sup/> | <sup> 170   <sup/> | <sup> 1384    <sup/> | <sup> 1090    <sup/> | <sup> 228   <sup/> | <sup> 0       <sup/> | <sup> 66 (4.77%)   <sup/> | <sup> 25       <sup/> | <sup> 0           <sup/> | <sup> 74   <sup/> | <sup> 20          <sup/> | <sup> 0       <sup/> | <sup> 10         <sup/> | <sup> 10     |
| <sup> LoadBalancer   <sup/> | <sup> Single4  <sup/> | <sup> Floodlight    <sup/> | <sup> 3889   <sup/> | <sup> 822    <sup/> | <sup> 476   <sup/> | <sup> 703864  <sup/> | <sup> 685158  <sup/> | <sup> 16492 <sup/> | <sup> 0       <sup/> | <sup> 2214 (0.31%) <sup/> | <sup> 449      <sup/> | <sup> 79          <sup/> | <sup> 77   <sup/> | <sup> 22          <sup/> | <sup> 0       <sup/> | <sup> 22         <sup/> | <sup> 0      |
| <sup> LoadBalancer   <sup/> | <sup> Linear4  <sup/> | <sup> Floodlight    <sup/> | <sup> 5474   <sup/> | <sup> 1036   <sup/> | <sup> 735   <sup/> | <sup> 319121  <sup/> | <sup> 314091  <sup/> | <sup> 4303  <sup/> | <sup> 0       <sup/> | <sup> 727 (0.23%)  <sup/> | <sup> 450      <sup/> | <sup> 53          <sup/> | <sup> 89   <sup/> | <sup> 43          <sup/> | <sup> 0       <sup/> | <sup> 1          <sup/> | <sup> 42     |
| <sup> LoadBalancer   <sup/> | <sup> BinTree  <sup/> | <sup> Floodlight    <sup/> | <sup> 24612  <sup/> | <sup> 6213   <sup/> | <sup> 2163  <sup/> | <sup> 4705379 <sup/> | <sup> 4642118 <sup/> | <sup> 62031 <sup/> | <sup> 0       <sup/> | <sup> 1230 (0.03%) <sup/> | <sup> 1419     <sup/> | <sup> 183         <sup/> | <sup> 226  <sup/> | <sup> 101         <sup/> | <sup> 0       <sup/> | <sup> 4          <sup/> | <sup> 97     |


### Custom installation if the provided VM image is not used
This section describes how the provided VM was set up.

#### Prerequisites

Download the ISO for Ubuntu 14.04.3 LTS 64-bit Desktop.

- Image:
  - URL: http://releases.ubuntu.com/14.04/ubuntu-14.04.3-desktop-amd64.iso
  - MD5 (please verify): cab6dd5ee6d649ed1b24e807c877c0ae

- VM parameters: 
  - VirtualBox Version 5.0.14 r105127
  - 4GB RAM, 32GB HDD, 2 CPUs
  - Use default settings everywhere unless noted otherwise
  - Installation of Ubuntu 14.04.03 LTS 64bit (English, default partitioning settings)
  - User: sdnracer, Password: sdnracer

- Install the VirtualBox Guest additions.

- Install the following packages on top of the fresh install:

```
$ sudo apt-get install git build-essential python-dev ant openjdk-7-jdk python-docutils python-networkx xdot graphviz python-pygraphviz python-matplotlib python-scipy python-numpy gnuplot
```

Dependencies due to:
- General: git, build-essential
- Hassel: python-dev
- Floodlight: ant, openjdk-7-jdk
- STS: python-docutils
- SDNRacer: python-networkx
- Viewing .dot files: xdot, graphviz
- Plotting: matplotlib, scipy, gnuplot
- Clustering: numpy

#### Installation of the SDNRacer code

This assumes an install in the home directory, but any other directory works just as well.

- Download and setup STS, POX, hassel:

```
cd ~
wget http://s3.miserez.org/iracer-pldiartifacteval/sts-hb.zip
wget http://s3.miserez.org/iracer-pldiartifacteval/pox-hb.zip
unzip sts-hb.zip
unzip pox-hb.zip
mv sts-hb sts
rmdir sts/pox
mv pox-hb sts/pox
rmdir sts/sts/hassel
cd sts
git clone https://bitbucket.org/colin_scott/hassel-sts.git sts/hassel
export ARCHFLAGS=-Wno-error=unused-command-line-argument-hard-error-in-future
(cd sts/hassel/hsa-python && source setup.sh)
```

- Download Floodlight, and build the jar file:

```
cd ~
wget http://s3.miserez.org/iracer-pldiartifacteval/floodlight-hb.zip
unzip floodlight-hb.zip
mv floodlight-hb floodlight
cd floodlight
ant
```

#### Installation of the SDNRacer code for contributers
Instructions such as the following may appear in other documentation meant for contributers. The instructions above are equivalent, and it is *not* necessary to run both for the PLDI artifact evaluation.

SDNRacer, STS, POX, Hassel:
```
cd ~
git clone https://github.com/jmiserez/sts.git
cd sts
git checkout hb
git submodule update --init --recursive
./tools/install_hassel_python.sh
```

Floodlight:
```
cd ~
git clone https://github.com/jmiserez/floodlight.git
cd floodlight
git checkout hb
ant
```