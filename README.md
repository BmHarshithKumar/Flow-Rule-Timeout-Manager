# Flow Rule Timeout Manager

## Problem Statement
This project implements timeout-based flow rule management using Mininet and Open vSwitch. The objective is to configure idle timeouts, automatically remove expired flow rules, demonstrate rule lifecycle, analyze network behavior, and validate timeout consistency through regression testing.

## Objective
- Configure idle timeout for flow rules
- Remove expired rules automatically
- Demonstrate rule lifecycle
- Analyze timeout behavior
- Perform regression testing

## Topology Used

h1 ---- s1 ---- h2

- h1 = Host 1
- h2 = Host 2
- s1 = Open vSwitch

## Software Requirements
- Ubuntu 24.04 LTS
- Mininet
- Open vSwitch
- Python

## Commands Used

Start topology:

sudo mn --topo single,2 --switch ovsk --controller none

Delete previous flow rules:

sudo ovs-ofctl del-flows s1

Add flow rule (h1 → h2):

sudo ovs-ofctl add-flow s1 "priority=100,idle_timeout=30,in_port=1,actions=output:2"

Add flow rule (h2 → h1):

sudo ovs-ofctl add-flow s1 "priority=100,idle_timeout=30,in_port=2,actions=output:1"

Display flow rules:

sudo ovs-ofctl dump-flows s1

Test connectivity:

h1 ping h2

## Working Procedure
1. Create Mininet topology with one switch and two hosts.
2. Configure flow rules with idle timeout.
3. Test communication between hosts using ping.
4. Observe flow rule entries.
5. Wait for timeout and verify automatic rule removal.
6. Re-add rules to validate consistent timeout behavior.

## Output
- Successful communication between h1 and h2
- Automatic deletion of rules after idle timeout
- Flow lifecycle demonstrated successfully

## Regression Testing
The timeout behavior was tested multiple times by:
- Re-adding flow rules
- Performing connectivity tests
- Verifying automatic flow removal

Result: PASS

## Conclusion
The project successfully implemented timeout-based flow rule management using Mininet. Idle timeout functionality worked correctly, expired rules were removed automatically, and behavior remained consistent during repeated testing.
