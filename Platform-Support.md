If we're targetting unix-y and Windows OSes, the following notes might be helpful:

- Ensure all scripts run outside Docker are not written in OS-dependant languages (e.g. Bash).
- Ensure third party components, such as Wireshark and ns-3, support a range of OSes