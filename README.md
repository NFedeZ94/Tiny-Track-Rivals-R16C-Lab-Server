# TTR R16C.4 — Garden Online Lab

Node.js 22, nessuna dipendenza npm esterna. `npm test` e `npm start`. Server autorevole, 6 circuiti, 10 sale, 8 piloti, 40 in coda, 120 connessioni; una gara attiva per default, fino a 10 configurabili dopo collaudo. Fisica 60 Hz, snapshot 20 Hz. Giardino Mini GP + eventi avanzati FIX22 gestiti dal server. Client R16C.4 obbligatorio. `/health` e `/test`; WebSocket `/ws-r16`. Variabili NODE_ENV=production, TTR_ALLOWED_ORIGINS (origini HTTPS effettive separate da virgola), TTR_MAX_ACTIVE_RACES=1, TTR_COMPACT_SNAPSHOTS=1, PORT assegnato dall’host. Non usare wildcard. Test sintetici locali non dimostrano prestazioni reali del piano gratuito.

Distribuzione: carica lo ZIP intatto e il workflow server in un repository di laboratorio. Il workflow verifica l’hash, estrae, testa e genera il ramo deploy-r16c4 con i sorgenti estratti. Collega l’hosting gratuito al ramo deploy-r16c4. Il ramo main resta archivio.

FIX22: condivide con il client i checkpoint Giardino e la guida CPU sul ponte. CPU online del Giardino con strategia Difficile, altri circuiti invariati; nessuna modifica alle statistiche dei veicoli. Eliminazione/telecamera sono funzioni offline del client, non modalità di questo server.
