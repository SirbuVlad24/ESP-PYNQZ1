# PYNQ X & O - Embedded Web Platform

Acest proiect implementează o platformă embedded completă pentru jocul Tic-Tac-Toe (X și O), utilizând placa de dezvoltare **PYNQ-Z1 / PYNQ-Z2** și un modul WiFi **ESP-01 (ESP8266)**. Sistemul permite controlul jocului prin butoanele fizice on-board și vizualizarea stării în timp real pe orice dispozitiv mobil conectat la rețeaua WiFi generată.

## Caracteristici Principale
* **Interfață Hardware (PL):** Navigare și control prin butoanele fizice (BTN0-BTN3) folosind un bloc AXI GPIO în FPGA.
* **Procesare Embedded (PS):** Logica jocului (matrice 3x3, validare câștigător) executată în Python pe procesorul Zynq.
* **Web Server Live:** Modulul ESP-01 configurat ca Access Point. Placa PYNQ generează dinamic codul HTML și îl trimite prin UART.
* **Transmisie Robustă:** Implementare protocol serial optimizat cu fragmentare ("chunking") la 63 octeți pentru a respecta limitarea buffer-ului hardware FIFO (64 octeți).

## Arhitectura Sistemului
1. **Stratul Hardware (Vivado):** Overlay custom ce include procesorul Zynq, UART0 (setat ca External Pin) și AXI GPIO.
2. **Stratul Software (Jupyter/Python):** Controller dedicat care gestionează driverul serial `XUartPs` de nivel jos.
3. **Comunicare WiFi:** Transmitere de comenzi AT către ESP-01 pentru inițializarea rețelei și servirea paginii web (HTML cu auto-refresh).

## Configurare Hardware (Pmod JA)
Pentru a asigura comunicarea între PYNQ și ESP-01, realizați următoarele conexiuni pe portul **Pmod JA**:

| Pin ESP-01 | Pin PYNQ Pmod JA | Descriere / Funcție |
| :--- | :--- | :--- |
| **VCC** | 3.3V / 5V | Alimentare (recomandat via adaptor 5V) |
| **GND** | Pin 5 sau Pin 11 | Masă comună (GND) |
| **TX** | **Pin 2** (RX) | Transmisie date către PYNQ |
| **RX** | **Pin 1** (TX) | Recepție date de la PYNQ |

## Instalare și Rulare

1. **Încărcare Fişiere:**
   Copiați notebook-ul Jupyter și fișierele de overlay (`.bit` și `.hwh`) pe placa PYNQ.

2. **Eliberarea Portului Serial (Important):**
   Pentru a preveni interferența consolei Linux cu portul UART0, rulați următoarele comenzi în terminal (sau în prima celulă Jupyter):
   ```bash
   sudo systemctl stop serial-getty@ttyPS0.service
   sudo fuser -k /dev/ttyPS0
   ```

3. **Execuția Codului:**
   Rulați celulele din notebook în ordine. Sistemul va încărca overlay-ul, va inițializa driverul UART și va configura modulul ESP-01.

## Mod de Utilizare

Conectați telefonul (sau laptopul) la rețeaua WiFi generată: `PYNQ_TTT`.

Deschideți un browser web și accesați adresa IP: `http://192.168.4.1`.

Folosiți butoanele plăcii PYNQ pentru a juca:

* `BTN0`: Mută cursorul pe rândul următor (↓).
* `BTN1`: Mută cursorul pe coloana următoare (→).
* `BTN2`: Schimbă simbolul activ (între X și O).
* `BTN3`: Confirmă mutarea în căsuța selectată.

Pagina web se va actualiza automat în timp ce jucați, reflectând instantaneu acțiunile de pe placă.

## Documentație Tehnică

Proiectul este însoțit de un raport tehnic detaliat, structurat conform cerințelor academice:

* Rezumat: Prezentare sintetică a obiectivelor și rezultatelor obținute.
* Introducere: Contextul proiectului și obiectivele detaliate.
* Fundamentare teoretică: Detalii despre arhitectura Zynq și protocolul UART.
* Proiectare și implementare: Descrierea overlay-ului hardware și a logicii software.
* Rezultate experimentale: Analiza resurselor hardware utilizate și validarea comunicației WiFi.
* Concluzii: Observații proprii și direcții de dezvoltare viitoare.
* Anexe: Codul sursă Python complet utilizat în cadrul proiectului.

## Bibliografie

* Hennessy, J. L., Patterson, D. A., Organizarea şi proiectarea calculatoarelor - interfața hardware/software, Editura All Educational, Bucureşti, 2002.
* Documentația oficială PYNQ-Z1 și resurse Xilinx Zynq-7000.
