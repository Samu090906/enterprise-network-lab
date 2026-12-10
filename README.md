# Progettazione e Sicurezza di una Rete Aziendale Multi-Ufficio (10 Step)

Report tecnico progressivo realizzato a seguito del percorso **Tecnico di Reti per la Cybersecurity con AI (CIS)**.  
Il repository documenta la costruzione passo dopo passo di un'infrastruttura di rete in **Cisco Packet Tracer**, partendo da una LAN minimale fino a una topologia aziendale multi-reparto con VLAN, firewall/ACL, server core, ridondanza e analisi dei log di console.

---

## 1. Obiettivo del progetto
Dimostrare in modo pratico e verificabile:
- Progettazione gerarchica e scalabile di una rete aziendale (cablata e wireless).
- Segmentazione del traffico tra reparti, ospiti e area server tramite VLAN e controllo accessi (ACL/Firewall).
- Configurazione dei servizi core (DHCP, DNS, Syslog) e protezione a livello 2 (Port Security, STP/EtherChannel).
- Diagnostica e validazione tramite comandi CLI, running-config e log di verifica.

---

## 2. Indice degli Step di Sviluppo

| Step | Cartella | Cosa viene realizzato | Stato |
| :--- | :--- | :--- | :--- |
| **01** | [`01-collega-2pc-switch-router-e-testa-ping`](./01-collega-2pc-switch-router-e-testa-ping) | Connettività LAN base tra 2 PC, switch e router; verifica gateway e ping | `[ ]` In corso |
| **02** | [`02-configura-gateway-routing-statico-e-testa-tracciamento`](./02-configura-gateway-routing-statico-e-testa-tracciamento) | Routing tra reti distinte e verifica percorsi tramite `ping` e `traceroute` | `[ ]` Da fare |
| **03** | [`03-aggiungi-firewall-o-acl-e-blocca-traffico-non-autorizzato`](./03-aggiungi-firewall-o-acl-e-blocca-traffico-non-autorizzato) | Regole ACL/Firewall per filtrare il traffico e test consentito vs bloccato | `[ ]` Da fare |
| **04** | [`04-crea-vlan-porte-access-e-trunk-su-switch`](./04-crea-vlan-porte-access-e-trunk-su-switch) | Creazione VLAN reparti, porte `access` e collegamenti `trunk` | `[ ]` Da fare |
| **05** | [`05-configura-port-security-e-simula-blocco-mac-non-autorizzato`](./05-configura-port-security-e-simula-blocco-mac-non-autorizzato) | Port Security su switch e simulazione blocco dispositivo non autorizzato | `[ ]` Da fare |
| **06** | [`06-attiva-server-dhcp-e-dns-e-verifica-assegnazione-ip`](./06-attiva-server-dhcp-e-dns-e-verifica-assegnazione-ip) | Configurazione server DHCP/DNS e verifica lease e risoluzione nomi | `[ ]` Da fare |
| **07** | [`07-centralizza-log-su-server-syslog-e-controlla-eventi`](./07-centralizza-log-su-server-syslog-e-controlla-eventi) | Invio centralizzato dei log di router e switch verso server Syslog | `[ ]` Da fare |
| **08** | [`08-configura-ridondanza-stp-o-etherchannel-e-testa-failover`](./08-configura-ridondanza-stp-o-etherchannel-e-testa-failover) | Link ridondanti con STP/EtherChannel e test di continuità su guasto link | `[ ]` Da fare |
| **09** | [`09-espandi-rete-a-piu-uffici-e-wireless-e-dividi-schemi`](./09-espandi-rete-a-piu-uffici-e-wireless-e-dividi-schemi) | Architettura completa multi-ufficio + Wi-Fi con moduli e screenshot dedicati | `[ ]` Da fare |
| **10** | [`10-verifica-completa-end-to-end-e-documenta-hardening-rete`](./10-verifica-completa-end-to-end-e-documenta-hardening-rete) | Collaudo end-to-end, riepilogo hardening e report finale | `[ ]` Da fare |

---

## 3. Piano di Indirizzamento IP e VLAN (Riferimento Globale)

| VLAN | Nome Reparto / Zona | Subnet | Default Gateway | Servizi / Note |
| :--- | :--- | :--- | :--- | :--- |
| **10** | Amministrazione | `192.168.10.0/24` | `192.168.10.1` | Postazioni cablate, accesso limitato ai server |
| **20** | Ufficio Tecnico / IT | `192.168.20.0/24` | `192.168.20.1` | Gestione apparati, SSH/console amministrativa |
| **30** | Uffici Operativi | `192.168.30.0/24` | `192.168.30.1` | Client cablati e Wi-Fi aziendale |
| **40** | Guest / Wi-Fi Ospiti | `192.168.40.0/24` | `192.168.40.1` | Isolata dalle VLAN interne e dai server |
| **99** | Management | `192.168.99.0/24` | `192.168.99.1` | Indirizzi di gestione switch e Access Point |
| **100** | Server Room / DMZ | `192.168.100.0/24` | `192.168.100.1` | Server DHCP, DNS, Syslog, Intranet |

---

## 4. Anteprima Visiva dell'Evoluzione

| Step | Stato | Anteprima Topologia |
| :--- | :--- | :--- |
| **01 - LAN Base** | In corso | *In preparazione* |

---

## 5. Architettura Generale e Scelte Progettuali
- **Segmentazione:** separazione logica tra reparti, ospiti, gestione apparati e server per ridurre la superficie di attacco e contenere eventuali movimenti laterali.
- **Controllo degli accessi:** filtraggio del traffico inter-VLAN tramite ACL/firewall e protezione delle porte di accesso con Port Security.
- **Affidabilità e osservabilità:** ridondanza sui collegamenti critici e raccolta centralizzata degli eventi su server Syslog per facilitare troubleshooting e audit.

---

## 6. Struttura di ogni cartella di Step
Ogni cartella numerata contiene:
- `README.md` — spiegazione di cosa è stato fatto, perché e risultati ottenuti.
- `topology/` — file `.pkt` dello step e immagine esportata della topologia.
- `configs/` — file `running-config` di router, switch e parametri server.
- `logs/` — output dei comandi `show`, `ping`, `traceroute` e log di verifica.
