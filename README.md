# HackersPlaybook

Summary of The Hacker’s Playbook

This paper will discuss the types of attacks that work and how they are used to get into the infrastructure of a network. SafeBreach has written a playbook which gives us an understanding on how and where attacks get access into the network and what could be done to prevent a breach.

SafeBreach is a company that deals with cybersecurity attacks and how to observe, mitigate or prevent them in the future. They simulate attacks safely in a controlled environment using different methods attackers would use to get into a network then try to find ways to prevent these attacks. They simulate attacks by either infiltration, lateral moves, or exfiltration and see if they could get the data and transfer it and see if it will be blocked or not, so they view blocked methods, and compare them to successful and unsuccessful prevention methods as well as view exfiltration pathways use to retrieve data and after they give recommend on what could be done to further secure the network.

Simulating the adversary
SafeBreach acts as the attacker which is called the adversary and uses different methods then to see how it is possible to get inside a network, navigate around the network then get out of the network. With some findings they observe that trusting the LAN, scanning outbound tracking scanning is not done often, ransomware is done on a regular basis and controllers and not fully optimized.

Simulating the adversary: Infiltration
The findings from infiltration were that malware that are packed is easily able to get into the defenses of a network, encrypted files tend to be not scanned and left to endpoint to deal with these threats instead of being blocked in the network, so more time the malware is easily being transferred on the perimeter of the network. Having depth in security should be used to block these packets like WannaCry 2.0 which has a 63% success rate in infiltrating a network as well as exe packed inside java scripts which normally has a success rate of 60.9% 

Simulating the adversary: Lateral movement
Lateral movement inside of the network of getting into one computer to another is like that of infiltration, worm or virus going through the LAN could easily be propagated if there are no security methods to block such virus. Methods like Petya worm, EnternalRocks, Lazarus Buffer transfer have similar success rates of 69.6-66.5% of moving laterally along the network. With that being the numbers, it raises the question of if internal traffic is safter than internet traffic if 2/3rd of the time the lateral movement of breaching nothing is really blocking or stopping the traffic within the network, so trusting the LAN is too high, so it is important to segment the network or have firewalls within the network not just the perimeter of the network where worms are able to move around.

Simulating the adversary: Exfiltration
With exfiltration we are dealing with getting out of the network which is after infiltrating and moving laterally moving around the network. Web traffic like HTTP get and http post has a 5.69 and 51.1 of getting out of the network without being scanned so it is more likely able to get data and leave the network using web traffic because encrypted traffic tends to beat scanners because they are not scanned. Likewise, open ports pose a threat like ntp on servers which has a 63.1 % of being exploited as well as port 443 and 80 has a 53.7% of being exploited and being able exfiltrate from a network. It would be good to have defenses that could stop or block traffic leaving the network because of an attack being able to infiltrate and move around the network.

Simulating the adversary: Remediation
In conclusion it is important that remediation is done. Finding solutions to problems because of weak security should always be done to reduce the chances of an attack. There would never be a complete prevention of attacks but through remediation it is able to reduce the numbers drastically. As they proved within 3 weeks where they implemented new methods, they managed to reduce infiltration from 30% to 8$, segmentation from 95$ to 33% and exfiltration from 50% to 29%. All this is done without the need to invest in new technology. It is always important to view conflicting rules and misconfigured and underutilized security methods.

In conclusion there are always ways the network of an infrastructure would be infiltrated, and exfiltrated but it is important that to always have in depth levels of security to block threats not just on one level but multiple levels of the infrastructure to protect important data. The idea is to reduce the ammount of attacks as much as possible which is why simulation of attacks like from SafeBreach is important.


