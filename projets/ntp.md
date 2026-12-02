# NTP

## Objectif du projet

Mise en place du protocole NTP au sein d'un environnement mixte (WIN + LIN) avec un mécanisme de FailOver.

Les techniciens seront capables de:

* déployer leur configuration sur un environnement de staging
* prouver le bon fonctionnement du protocole en s'aidant de:
  * Commandes analysant le flux réseau entre les nœuds ntp.
  * Logs pour suivre les différents événements gérés par les services ntp.
  * Agir sur leur configuration ainsi que sur la sécurité pour remettre en service de temps.

#### Infrastructure d'intégration

| Role                    | OS               | IP        |
| ----------------------- | ---------------- | --------- |
| NTP SRV                 | DEBIAN 13        | 10.0.X.10 |
| NTP WIN CLI (FAIL OVER) | W2k25 Base       | 10.0.X.11 |
| NTP LIN CLI             | UBUNTU 26.04 LTS | 10.0.X.12 |

<figure><img src="../.gitbook/assets/image (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

DIAGRAM AS CODE (eraser)

```ssh-config
//eraser
ADMIN-SYS [icon: user]
INTERNET GATEWAY [icon: aws-internet-gateway]

VPC LN3 [icon: aws-vpc] {
  SUBNET PUBLIC{
    SSH-SRV [icon: vpn]
    NAT-SRV [icon: gcp-cloud-nat]
  }

  SUBNET PRIVATE{
    NTP-SRV-LIN[icon: linux]
    NTP-CLI-LIN[icon: linux]
    NTP-CLI-WIN[icon: windows]
  }
}

//INBOUND
ADMIN-SYS -> INTERNET GATEWAY
INTERNET GATEWAY -> SSH-SRV : SSH-22
SSH-SRV -> SUBNET PRIVATE : SSH-22, RDP-3389, NTP-123

NTP-SRV-LIN -> NTP-CLI-LIN : UDP-123
NTP-SRV-LIN -> NTP-CLI-WIN : UPD-123

//OUTBOUND
SUBNET PRIVATE -> NAT-SRV : ALL TRAFFIC
NAT-SRV -> INTERNET GATEWAY: ALL TRAFFIC
```

## Backlog

{% embed url="https://github.com/orgs/CPNV-ES-LIN3/projects/9" %}
