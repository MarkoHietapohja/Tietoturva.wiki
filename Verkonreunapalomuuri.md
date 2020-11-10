# Suunnitelma testiverkosta
Palomuuria ja konfiguraatioita testataan verkossa, joka on kuvattu alla:

 ---- laita linkki kuvaan-----

## Palomuurin verkkoliitynnät

![Verkonreunapalomuurin liitynnät](https://github.com/MarkoHietapohja/Tietoturva/blob/master/Docs/Pics/VerkonreunaPalomuuri-PalomuuriNIC.png)

## CentOS-palomuurin asetukset
käyttöjärjestelmä CentOS 8.2
Luodut tunnukset:
| Tunnus | Salasana |
|---|---|
root | Q2werty
markoh | Q2werty

### Palomuurin graafinen käyttöliittymä
Koneeseen asennettiin firewall-config GUI komennolla `yum install firevall-config`

### Määritellyt säännöt komennolla 

`firewall-cmd --zone=public --list-all --permanent`

```
public
  target: default
  icmp-block-inversion: no
  interfaces: 
  sources: 
  services: cockpit dhcpv6-client ssh
  ports: 
  protocols: 
  masquerade: no
  forward-ports: 
  source-ports: 
  icmp-blocks: 
  rich rules: 
	rule family="ipv4" source address="192.168.0.0/16" drop
	rule family="ipv4" source address="172.16.0.0/12" drop
	rule family="ipv4" source address="10.0.0.0/8" drop
```