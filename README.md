# Campus LAN – Cisco Packet Tracer

A small multi-room wired and Wi-Fi local area network built and tested in Cisco Packet Tracer. A single server provides DHCP and web services to wired PCs, a printer, a laptop and a smartphone across four rooms.

## Network overview

- **Network:** 192.168.1.0/24 (single subnet, no router)
- **Server:** Server-1, static IP 192.168.1.10
- **DHCP:** pool starts at 192.168.1.100 (50 users), served by Server-1
- **Wi-Fi:** SSID `Campus`, WPA2-PSK (AES), on an Access Point-PT
- **Web service:** HTTP on Server-1 with a custom home page

## Rooms and devices

| Room | Devices |
|---|---|
| Server Room | Server-1, SW-Core (2960 switch) |
| Computer Lab | SW-Lab (2960 switch), LAB-PC1, LAB-PC2 |
| Admin Office | Admin-PC, Printer-1 |
| Reception | Access Point-PT, Laptop (wireless module), Smartphone |

Wired links use copper straight-through cables. SW-Core connects the server, SW-Lab, Admin-PC, Printer-1 and the access point.

## What I configured

1. Static IP (192.168.1.10 / 255.255.255.0) on Server-1.
2. DHCP service on Server-1 with pool `serverPool`, start address 192.168.1.100, mask 255.255.255.0, 50 users.
3. HTTP service on Server-1 and an edited `index.html` home page.
4. Wi-Fi on the access point: SSID `Campus`, WPA2-PSK.
5. Replaced the laptop's wired module with a wireless module (WPC300N).
6. Set all clients to DHCP and connected the laptop and smartphone to `Campus`.

## Testing

- Every client received an address from the DHCP pool.
- Admin-PC pinged Server-1 and other devices in different rooms with 0% packet loss.
- The laptop, connected over Wi-Fi, opened `http://192.168.1.10` in the Packet Tracer web browser and loaded the server's home page.

## Screenshots

<table>
  <tr>
    <th align="center">Topology</th>
    <th align="center">DHCP Pool</th>
  </tr>
  <tr>
    <td><img src="screenshots/topology.png" alt="Topology with four labelled rooms" width="100%"></td>
    <td><img src="screenshots/dhcp-pool.png" alt="DHCP service on Server-1" width="100%"></td>
  </tr>
  <tr>
    <th align="center">Ping Test</th>
    <th align="center">Web Test</th>
  </tr>
  <tr>
    <td><img src="screenshots/ping-test.png" alt="Admin-PC pinging devices in other rooms" width="100%"></td>
    <td><img src="screenshots/web-test.png" alt="Laptop loading the server page over Wi-Fi" width="100%"></td>
  </tr>
</table>

## Files

- `Local Area Network.pkt` – the Packet Tracer project file

## Skills practised

IP addressing, DHCP, switching, wireless access point configuration (WPA2), HTTP services, network testing with ping and a web browser.