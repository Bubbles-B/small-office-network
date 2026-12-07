# IP Plan: Mabena & Partners

**Head office uses 10.10.0.0/16 and the branch uses 10.20.0.0/16.**
**Each VLAN gets its own subnet, sized for today's devices plus 50% growth.**
**The third octet matches the VLAN number.**

<table border="1" cellpadding="8" cellspacing="0">
  <thead>
    <tr>
      <th>VLAN</th>
      <th>Name</th>
      <th>Subnet</th>
      <th>Gateway</th>
      <th>DHCP range</th>
      <th>Static addresses</th>
      <th>Why this size</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>10</td>
      <td>Staff</td>
      <td>10.10.10.0/27</td>
      <td>10.10.10.1</td>
      <td>.6 to .30</td>
      <td>Printer .5</td>
      <td>16 devices + 50% growth + gateway = 25, so a /27 (30 usable)</td>
    </tr>
    <tr>
      <td>20</td>
      <td>Finance</td>
      <td>10.10.20.0/?</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>30</td>
      <td>Management</td>
      <td>10.10.30.0/?</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>40</td>
      <td>Servers</td>
      <td>10.10.40.0/?</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>50</td>
      <td>Guest Wi-Fi</td>
      <td>10.10.50.0/?</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>99</td>
      <td>Network management</td>
      <td>10.10.99.0/?</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Branch 10</td>
      <td>Branch users</td>
      <td>10.20.10.0/?</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Branch 99</td>
      <td>Branch management</td>
      <td>10.20.99.0/?</td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>
