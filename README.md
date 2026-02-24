# System Zarządzania Projektami 

## Opis
Zintegrowane środowisko informatyczne wspierające administrację publiczną w planowaniu, realizacji i monitorowaniu projektów. System umożliwia definiowanie harmonogramów, alokację zasobów, śledzenie postępów, zarządzanie budżetem i ryzykiem oraz bezpieczną wymianę dokumentacji projektowej. Projekt zrealizowano zgodnie z Pryncypiami Architektury Informacyjnej Państwa (AIP).

## Architektura i Technologie
* **Frontend:** Aplikacja kliencka SPA (HTML5/JavaScript) działająca z poziomu przeglądarki.
* **Backend:** Klastry serwerów aplikacji z mikroserwisami (Java Runtime).
* **Baza Danych:** Klaster PostgreSQL 15 w trybie Master-Standby z szyfrowaniem TDE.
* **Load Balancing:** Redundantny klaster Nginx / HAProxy.
* **Infrastruktura:** Chmura prywatna wirtualizowana (m.in. VMware vSphere), wspierana przez Infrastructure as Code (Terraform/Ansible).

## Topologia Sieci (VLAN)
* **VLAN 10 (DMZ):** Strefa zdemilitaryzowana dla Load Balancerów. Dostęp z Internetu filtrowany przez zaporę (Firewall).
* **VLAN 20 (APP):** Strefa serwerów aplikacji. Ruch dopuszczony wyłącznie z DMZ oraz z bazą danych.
* **VLAN 30 (DB):** Strefa bazy danych o najwyższym poziomie izolacji. Nasłuchuje połączeń wyłącznie ze strefy aplikacji na porcie 5432.
* **VLAN 99 (MGMT):** Sieć zarządzająca dostępna wyłącznie dla administratorów przez bezpieczny tunel VPN.

## Bezpieczeństwo
* Autentykacja oparta o Krajowy Węzeł Identyfikacji Elektronicznej (Login.gov.pl) oraz wewnętrzne Active Directory (AD).
* Uprawnienia zarządzane w oparciu o model RBAC (Role-Based Access Control).
* Pełne szyfrowanie komunikacji za pomocą TLS 1.3 z certyfikatami Wildcard.
* Ochrona ruchu aplikacyjnego przez Web Application Firewall (WAF) m.in. przed atakami z listy OWASP Top 10.
* Centralne logowanie i audytowanie zdarzeń przesyłane do serwera SIEM w czasie rzeczywistym.

