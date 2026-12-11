# Confronto tra i sistemi


## 1. METIS Detecting Fake AS-PATHs Based on Link Prediction

METIS analizza gli *unseen AS links*. I link già conosciuti vengono esclusi usando il dataset CAIDA AS Relationships. Gli altri sono divisi in Type-1 links (con almeno un nuovo AS) e Type-2 links (tra AS già conosciuti). Per i primi usa tre regole; per i secondi usa il link predictor SEAL e sette regole per determinare il confidence score dei link sospetti.

Il modello usa anche informazioni provenienti da IRR e ASRank, tra cui posizione geografica, tipo e dimensione degli AS.

## 2. ARES Comprehensive Path Hijacking Detection via Routing Tree

ARES costruisce un *Observed Prefix's Routing Tree* (OPRT) per ogni prefisso e confronta gli OPRT dei prefissi appartenenti allo stesso origin AS attraverso la *Weighted Edit Distance* (WED). I pesi degli archi dipendono dalla frequenza del link, dalla distanza geografica, da ASRank, dal numero di vantage point (VP) e dalla distanza dall'origin AS.

Gli alberi simili vengono raggruppati mediante clustering. La formazione di un nuovo cluster genera un candidato che viene valutato attraverso quattro heuristic rules (H1–H4). La soglia di clustering è ricavata dai dati storici mediante knee point e Median Absolute Deviation (MAD).

## 3. ARTEMIS Neutralizing BGP Hijacking Within a Minute

ARTEMIS confronta i BGP updates dei prefissi protetti con la configurazione locale, che contiene i prefissi, gli origin AS e i neighbor AS autorizzati. Per subprefix hijacking, squatting, Type-0 e Type-1 hijacking, il controllo si basa sulla configurazione dell'operatore.

Per Type-N hijacking con N ≥ 2 utilizza anche lo storico dei directed AS-links. Lo Stage 1 applica due regole sulla presenza del reverse AS-link e sugli AS comuni nei percorsi. Lo Stage 2, opzionale, permette di raccogliere ulteriori osservazioni e filtrare gli allarmi in base alla diffusione dell'evento.

## 4. BEAM Learning with Semantics: Towards a Semantics-Aware Routing Anomaly Detection System

BEAM apprende i *routing roles* degli AS mediante graph embedding, tenendo conto della gerarchia e della prossimità tra AS. Quando cambia una rotta BGP, confronta il vecchio e il nuovo AS-PATH attraverso una misura di differenza semantica (*path difference*), ottenuta allineando i due percorsi.

La decisione dipende dalla differenza tra i percorsi e dal numero di VP che osservano il cambiamento. Le relative soglie sono adattive. Non vengono utilizzate heuristic rules esplicite analoghe alle Type-1/Type-2 rules di METIS o alle H1–H4 di ARES.

## 5. HEAP Reliable Assessment of BGP Hijacking Attacks

HEAP verifica la legittimità degli allarmi relativi a strict subMOAS. Non è un detector generalizzato di path hijacking: il suo obiettivo è ridurre i falsi positivi mediante tre tipi di evidenza: IRR, relazioni topologiche tra vittima e sospetto attaccante e *Cryptographic Assurance* con SSL/TLS.

Se almeno uno dei filtri fornisce un'evidenza sufficiente secondo le ipotesi del metodo, l'evento viene legittimato. L'assenza di tale evidenza non dimostra che si tratti di un hijacking.

## 6. Argus Detecting Prefix Hijackings in the Internet with Argus

L'*Anomaly Monitoring Module* (AMM) cerca origin AS, coppie e triple di AS non osservati in precedenza. Il *Live-IP Retrieving Module* (LRM) seleziona un IP rappresentativo del prefisso. Il *Hijacking Identification Module* (HIM) verifica la correlazione tra le rotte BGP e la raggiungibilità dell'IP da diversi looking glass e route server (*eyes*).

Il risultato è un *hijacking fingerprint*, calcolato mediante la correlazione di Pearson. L'allarme dipende dal valore della correlazione e dalla sua persistenza nel tempo.

## 7. Confronto

### 7.1 Detection methods

| Method | METIS  | ARES | ARTEMIS | BEAM | HEAP | Argus |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| AS relationships / routing topology | X | X | — | X | X | — |
| Link prediction (SEAL) | X | — | — | — | — | — |
| Observed Prefix’s Routing Tree (OPRT) | — | X | — | — | — | — |
| Weighted Edit Distance (WED) | — | X | — | — | — | — |
| Clustering | — | X | — | — | — | — |
| Routing role embedding | — | — | — | X | — | — |
| Path difference | — | — | — | X | — | — |
| Local ground truth | — | — | X | — | — | — |
| IRR | X | — | — | — | X | — |
| Active data-plane measurements | — | — | — | — | X | X |
| Cryptographic Assurance (SSL/TLS) | — | — | — | — | X | — |
| Hijacking fingerprint (Pearson correlation) | — | — | — | — | — | X |

### 7.2 Heuristic rules


| Method | METIS | ARES | ARTEMIS | BEAM | HEAP | Argus |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Unseen AS links / Adjacency Anomaly (AA) | X | X | X | — | — | X |
| ASN registration / ASN and AS-PATH rules | X | — | — | — | — | — |
| Valley-free violation | X | X | — | — | — | — |
| AS geography / Traffic detour | X | — | — | — | — | — |
| Partial edit distance | — | X | — | — | — | — |
| Size of new cluster | — | X | — | — | — | — |
| Historical information | — | X | — | — | — | — |
| Reverse AS-link / Common ASes | — | — | X | — | — | — |
| IRR inference / Topology analysis | — | — | — | — | X | — |
| Origin Anomaly  / Policy Anomaly | — | — | — | — | — | X |

 BEAM non presenta una serie analoga di filtri manuali. 

## 8. Heuristic rules e thresholds

Le condizioni logiche sono riportate anche quando non esiste una soglia numerica. Le finestre temporali e i pesi sono parametri operativi, non necessariamente cutoff di allarme.

### METIS

**Reliable links:** unione degli ultimi 6 mesi dei dataset CAIDA AS Relationships.

**Type-1 rules** — link sospetto se si verifica una delle condizioni:

1. *Reserved ASN*: il nuovo ASN appartiene a uno spazio riservato.
2. *WHOIS registration*: il nuovo ASN non è registrato presso nessuno dei 5 RIR.
3. *Last hop*: il nuovo ASN non è l'ultimo AS del percorso. L'osservazione che più del 97% dei nuovi AS siano stub AS motiva la regola, ma non è una soglia.

**Type-2 rules** — SEAL prediction value > 0.8: link accettato; altrimenti viene calcolato il confidence score, inizialmente pari a 0:

1. *AS-PATH length*: lunghezza maggiore della soglia preimpostata → +1.
2. *Single-digit ASN*: ASN a destra del link composto da una sola cifra → +1.
3. *Edit distance*: distanza tra le rappresentazioni decimali degli ASN uguale a 1 → +1.
4. *Loop*: il link sospetto appartiene a un loop nell'AS-PATH → +1.
5. *Valley-free violation*: il percorso viola la valley-free rule → +1.
6. *Traffic detour*: presenza di una deviazione del percorso → +1.
7. *Domestic link*: il link sospetto è terminale e collega AS dello stesso paese → −2.

Il valore della soglia di lunghezza, il criterio quantitativo del detour e gli eventuali cutoff del confidence score non sono verificati.

### ARES

1. **H1 – Partial edit distance:** considera solo il contributo dei nuovi link al confronto tra OPRT. Merge se la distanza parziale è inferiore alla soglia di clustering θ; la sola rimozione di link non contribuisce al costo di inserimento.
2. **H2 – Size of new cluster:** un nuovo cluster con almeno 10 prefissi è considerato normale; il criterio sfrutta l'ipotesi che le variazioni di policy coinvolgano spesso molti prefissi.
3. **H3 – Historical information:** un cluster è legittimato se esiste un OPRT storico normale con WED inferiore a θ.
4. **H4 – Existing relationships:** esamina i link di peso elevato. Un link assente dal dataset CAIDA o che determina una valley-free violation mantiene l'evento sospetto. Non è verificato un numero preciso di link da esaminare.

**Thresholds e parametri:** θ = knee point + 4 MAD, calcolato sulle distanze di merge del giorno precedente; main cluster con più di 10 prefissi; snapshot ogni 5 minuti; stabilità del prefisso superiore a 3 minuti. Il route flap damping filtra le rotte instabili. Per i pesi degli archi: costanti C1 = C2 = 1000, link frequency 0.6 e geography (corretta mediante ASRank) 0.4; il peso viene ulteriormente corretto per numero di VP e distanza dall'origin. Questi pesi non sono soglie di allarme.

### ARTEMIS

- **Local ground truth:** un annuncio incompatibile con i prefissi, gli origin AS o i neighbor AS autorizzati è sufficiente per rilevare i rispettivi tipi di hijacking; non serve un cutoff statistico.
- **Stage 1, Rule 1:** un nuovo directed AS-link è sospetto se il reverse AS-link non è presente nello storico.
- **Stage 1, Rule 2:** se il reverse link è conosciuto, si controllano gli AS comuni a sinistra del link nei percorsi storici e nel nuovo percorso; un'intersezione non vuota mantiene il sospetto.
- **Stage 2 (optional):** attesa di 5 minuti negli esperimenti e numero minimo di monitor distinti. I cutoff 2, 4 e 20 sono configurazioni alternative valutate nel paper.

**Historical window:** 10 mesi per lo storico dei link. La configurazione locale e le due regole hanno ruoli diversi: la prima verifica l'autorizzazione, le seconde inferiscono il sospetto sulla base dei percorsi osservati.

### BEAM

Non sono presenti heuristic rules esplicite di filtraggio analoghe a quelle di METIS e ARES. Le decisioni si basano sui seguenti threshold:

- **Path difference threshold:** il cambio di percorso è sospetto quando la differenza supera th_d.
- **VP threshold :** l'evento è anomalo quando il numero di VP distinte che osservano cambiamenti sospetti supera th_v.
- **Sliding window / historical reference:** 2 ore nella valutazione; i due threshold sono ricavati dalle distribuzioni storiche tramite knee point (kneed). Non hanno un valore numerico universale.

Le euristiche proposte come sviluppi futuri per le rotte persistenti e per i MOAS legittimi non fanno parte del detector valutato nel paper.

### HEAP

**Strict subMOAS:** il più specifico deve essere strettamente contenuto nel prefisso padre e soddisfare la condizione di conflitto di origine definita nel paper.

**IRR:**

1. Relazione commerciale o amministrativa tra gli AS: deve esistere almeno un percorso idoneo nel grafo IRR (import, organizzazione o maintainer comune).
2. Diritto d'uso del prefisso: deve esistere almeno un percorso IRR che colleghi il prefisso al suo origin sospetto attraverso le relazioni di autorizzazione.

**Topology analysis:** è sufficiente almeno un AS-PATH idoneo in cui la vittima preceda il sospetto attaccante, leggendo il percorso da sinistra a destra (monitor → origin). Si tratta di una condizione di legittimazione basata sulla topologia, non di un controllo valley-free generale.

**Cryptographic Assurance (SSL/TLS):**

1. Disponibilità di almeno un host TLS nel prefisso con chiave pubblica nota prima dell'evento.
2. Unicità della chiave nella ground truth (è ammesso il riuso sullo stesso host per protocolli diversi).
3. Esclusione degli host coinvolti in subMOAS durante la raccolta della ground truth.
4. Persistenza dell'evento durante la scansione; scarto delle misure non riferibili all'evento.
5. Handshake SSL/TLS riuscito.
6. Almeno una chiave pubblica invariata rispetto alla ground truth: evidenza di legittimità secondo il filtro.

**Parametri di raccolta:** snapshot BGP ogni 2 ore nell'esperimento; snapshot IRR giornalieri. Non sono soglie minime di durata di un hijacking. Le percentuali di legittimazione e di chiavi invariate riportate nei risultati non sono cutoff decisionali.

### Argus

**Anomaly Monitoring Module (AMM):**

1. **Origin Anomaly (OA):** origin AS non presente nello storico del prefisso.
2. **Adjacency Anomaly (AA):** coppia consecutiva di AS non presente nello storico.
3. **Policy Anomaly (PA):** tripla consecutiva di AS non presente nello storico.

Le voci inattive da più di 2 mesi vengono rimosse dal database. Le anomalie verificate come normali vengono aggiunte allo storico.

**Live-IP Retrieving Module (LRM):** l'IP deve appartenere al prefisso anomalo, ma non a un suo più specifico già annunciato. Si preferisce un IP attualmente raggiungibile; in mancanza si seleziona quello storicamente più attivo.

**Hijacking Identification Module (HIM):**

- **Fingerprint threshold :** correlazione di Pearson > 0.6.
- **Duration threshold :** Pearson deve restare sopra μ per almeno 10 secondi per identificare uno stable hijacking.
- **Observation window :** 120 secondi dopo l'anomalia.
- **Sampling interval:** 1 secondo per le misure BGP e ping.

I valori μ = 0.6 e T = 10 s sono i default riportati nel paper. Il numero di eyes è un parametro di deployment, non un cutoff di allarme; 40 nella configurazione sperimentale di riferimento.

## PAPER

[1] C. Zhang, C. Miao, C. An, A. Hong, N. Wang, Z. Wang, J. Wang, “Metis: Detecting Fake AS-PATHs Based on Link Prediction,” *2023 IEEE Symposium on Computers and Communications (ISCC)*, pp. 656–662, 2023. [DOI: 10.1109/ISCC58397.2023.10218104](https://doi.org/10.1109/ISCC58397.2023.10218104).

[2] Y. Tao, C. Zhang, C. An, S. Zhuang, J. Wang, C. Miao, “Ares: Comprehensive Path Hijacking Detection via Routing Tree,” *34th USENIX Security Symposium*, pp. 803–821, 2025. [Paper](https://www.usenix.org/system/files/usenixsecurity25-tao.pdf).

[3] P. Sermpezis, V. Kotronis, P. Gigis, X. Dimitropoulos, D. Cicalese, A. King, A. Dainotti, “ARTEMIS: Neutralizing BGP Hijacking Within a Minute,” *IEEE/ACM Transactions on Networking*, vol. 26, no. 6, pp. 2471–2486, 2018. [DOI: 10.1109/TNET.2018.2869798](https://doi.org/10.1109/TNET.2018.2869798).

[4] Y. Chen, Q. Yin, Q. Li, Z. Liu, K. Xu, Y. Xu, M. Xu, Z. Liu, J. Wu, “Learning with Semantics: Towards a Semantics-Aware Routing Anomaly Detection System,” *33rd USENIX Security Symposium*, pp. 5143–5160, 2024. [Paper](https://www.usenix.org/conference/usenixsecurity24/presentation/chen-yihao).

[5] J. Schlamp, R. Holz, Q. Jacquemart, G. Carle, E. W. Biersack, “HEAP: Reliable Assessment of BGP Hijacking Attacks,” *IEEE Journal on Selected Areas in Communications*, vol. 34, no. 6, pp. 1849–1861, 2016. [DOI: 10.1109/JSAC.2016.2558978](https://doi.org/10.1109/JSAC.2016.2558978).

[6] X. Shi, Y. Xiang, Z. Wang, X. Yin, J. Wu, “Detecting Prefix Hijackings in the Internet with Argus,” *ACM Internet Measurement Conference (IMC)*, pp. 15–28, 2012. [DOI: 10.1145/2398776.2398779](https://doi.org/10.1145/2398776.2398779).
