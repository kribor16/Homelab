## Setting up VLAN
The goal:<b>
  <img width="1954" height="1002" alt="image" src="https://github.com/user-attachments/assets/834c571c-bac2-4ac5-b24c-29a840cef735" />

Made a mistake her the first time but hey, now I know. Removed ports from VLAN 1 before changing their PVID. Untagged traffic was still
assigned to VLAN 1, which the ports were no longer members of, so everything was
dropped and I lost access. Fixed this with a factory reset. Correct order: set PVID
first, verify access, then remove ports from VLAN 1 (management port last).

<img width="1201" height="1008" alt="image" src="https://github.com/user-attachments/assets/481d4ede-94e5-41e0-8d67-49796472901d" />
<img width="1201" height="1008" alt="image" src="https://github.com/user-attachments/assets/30761d38-8f19-4444-9f1e-ec4eef3dfea1" />
(Also removed the ports from VLAND1 DEFAULT)

