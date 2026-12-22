# Comparison of Detection Systems


## 1. METIS Detecting Fake AS-PATHs Based on Link Prediction

METIS analyzes *unseen AS links*. Known links are excluded using the CAIDA AS Relationships dataset. The remaining links are classified as Type-1 links (involving at least one new AS) and Type-2 links (between known ASes). For the former, METIS uses three rules; for the latter, it uses the SEAL link predictor and seven rules to determine the confidence score of suspicious links.

The model also uses information from IRR and ASRank, including the geographical location, type, and size of ASes.

## 2. ARES Comprehensive Path Hijacking Detection via Routing Tree

ARES constructs an *Observed Prefix's Routing Tree* (OPRT) for each prefix and compares the OPRTs of prefixes belonging to the same origin AS using the *Weighted Edit Distance* (WED). Edge weights depend on link frequency, geographical distance, ASRank, the number of vantage points (VPs), and the distance from the origin AS.

Similar trees are grouped through clustering. The formation of a new cluster generates a candidate that is evaluated using four heuristic rules (H1–H4). The clustering threshold is derived from historical data using the knee point and Median Absolute Deviation (MAD).

## 3. ARTEMIS Neutralizing BGP Hijacking Within a Minute

ARTEMIS compares BGP updates for protected prefixes with the local configuration, which contains authorized prefixes, origin ASes, and neighbor ASes. For subprefix hijacking, squatting, Type-0 and Type-1 hijacking, detection is based on the operator's configuration.

For Type-N hijacking with N ≥ 2, ARTEMIS also uses historical directed AS-links. Stage 1 applies two rules based on the presence of the reverse AS-link and common ASes in the paths. The optional Stage 2 collects additional observations and filters alarms based on the propagation of the event.

## 4. BEAM Learning with Semantics: Towards a Semantics-Aware Routing Anomaly Detection System

BEAM learns the *routing roles* of ASes through graph embedding, taking into account the hierarchy and proximity of ASes. When a BGP route changes, it compares the old and new AS-PATHs using a measure of semantic difference (*path difference*), obtained by aligning the two paths.

The decision depends on the difference between the paths and the number of VPs observing the change. The corresponding thresholds are adaptive. No explicit heuristic rules analogous to the Type-1/Type-2 rules of METIS or the H1–H4 rules of ARES are used.

## 5. HEAP Reliable Assessment of BGP Hijacking Attacks

HEAP assesses the legitimacy of alarms related to strict subMOAS events. It is not a general-purpose path hijacking detector: its objective is to reduce false positives using three types of evidence: IRR, topological relationships between the victim and the suspected attacker, and *Cryptographic Assurance* using SSL/TLS.

If at least one filter provides sufficient evidence under the assumptions of the method, the event is classified as legitimate. The absence of such evidence does not establish that the event is a hijacking.

## 6. Argus Detecting Prefix Hijackings in the Internet with Argus

The *Anomaly Monitoring Module* (AMM) looks for previously unseen origin ASes, AS pairs, and AS triples. The *Live-IP Retrieving Module* (LRM) selects a representative IP address within the prefix. The *Hijacking Identification Module* (HIM) examines the correlation between BGP routes and IP reachability from different looking glasses and route servers (*eyes*).

The result is a *hijacking fingerprint*, computed using Pearson correlation. The alarm depends on the correlation value and its persistence over time.

## 7. Comparison

The papers do not define the boundary between method and heuristic, so this comparison uses its own criterion. Each element belongs to one category only:

- **Data source**: *where* the information comes from.
- **Method**: *how* the system processes the data to obtain a score, a comparison, or a piece of evidence.
- **Heuristic**: a hand-written "if… then…" rule based on what *usually* happens. It can be wrong even when the data are correct.

### 7.1 Overview

| System | Data sources | Method | Heuristics |
|---|---|---|---|
| **METIS** | BGP, CAIDA AS Relationships, RIR records, AS country | Comparison with known links, then link prediction (SEAL) | Type-1 rules flag links with a new AS; Type-2 rules rank the links rejected by SEAL |
| **ARES** | BGP, routing history, CAIDA AS Relationships, ASRank, AS location | OPRT + WED + clustering | H1–H4 reduce false alarms |
| **ARTEMIS** | BGP, routing history, operator configuration | Comparison with the configuration; for N ≥ 2, comparison with known links | Rules 1 and 2 and Stage 2 decide which new links raise an alarm (only N ≥ 2) |
| **BEAM** | BGP, routing history, CAIDA AS Relationships | Routing role embedding + path difference | None |
| **HEAP** | External alarms, BGP, IRR, active measurements | Search for registered relationships in IRR; TLS key comparison | Topology analysis, one of the three filters |
| **Argus** | BGP, routing history, active measurements | Comparison with known origins, pairs, and triples, then hijacking fingerprint | None |

### 7.2 Data sources

Only the data used by the system to reach a decision are listed, not those used by the authors for simulation or validation.

| Data source | METIS | ARES | ARTEMIS | BEAM | HEAP | Argus |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Routing history | — | X | X | X | — | X |
| CAIDA AS Relationships | X | X | — | X | — | — |
| ASRank | — | X | — | — | — | — |
| AS location | X | X | — | — | — | — |
| RIR registration records | X | — | — | — | — | — |
| IRR | — | — | — | — | X | — |
| Operator configuration (local ground truth) | — | — | X | — | — | — |
| External alarms | — | — | — | — | X | — |
| Active measurements | — | — | — | — | X | X |

**What each source is**

- **Routing history**: what the system has already observed and stored as a reference, such as past links and origins (ARTEMIS, Argus), normal routing trees (ARES), or recent route changes used to set the thresholds (BEAM).
- **CAIDA AS Relationships**: a public dataset that lists which ASes are connected and whether they are customer–provider or peers.
- **ASRank**: a CAIDA ranking that indicates how high an AS is in the Internet hierarchy.
- **AS location**: the country or geographical position of an AS.
- **RIR registration records**: the records of the five regional registries that assign AS numbers; METIS also uses the list of reserved AS numbers.
- **IRR**: Internet Routing Registries, public databases in which operators declare who manages a prefix, which AS may announce it, and their routing policies.
- **Operator configuration (local ground truth)**: the list, provided by the network operator, of its own prefixes, authorized origin ASes, and neighbor ASes.
- **External alarms**: suspicious events reported by another detection system, which HEAP receives as input.
- **Active measurements**: real traffic sent to the affected prefix to see what responds: TLS connections in HEAP, `ping` in Argus.

### 7.3 Methods

| Method | METIS | ARES | ARTEMIS | BEAM | HEAP | Argus |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Comparison with known links or origins | X | — | X | — | — | X |
| Comparison with the operator configuration | — | — | X | — | — | — |
| Link prediction (SEAL) | X | — | — | — | — | — |
| Observed Prefix’s Routing Tree (OPRT) | — | X | — | — | — | — |
| Weighted Edit Distance (WED) | — | X | — | — | — | — |
| Clustering | — | X | — | — | — | — |
| Routing role embedding | — | — | — | X | — | — |
| Path difference | — | — | — | X | — | — |
| Search for registered relationships | — | — | — | — | X | — |
| TLS key comparison (Cryptographic Assurance) | — | — | — | — | X | — |
| Hijacking fingerprint (Pearson correlation) | — | — | — | — | — | X |

**What each method means**

- **Comparison with known links or origins**: checks whether a link between two ASes, the origin of a prefix, or a sequence of three ASes has been seen before; if not, it must be examined. METIS and ARTEMIS check links only; Argus checks all three (Adjacency, Origin, and Policy Anomaly).
- **Comparison with the operator configuration**: checks whether the announced prefix, its origin AS, and its neighbor AS are among those authorized by the operator.
- **Link prediction (SEAL)**: a neural network estimates, from the known AS graph, how likely it is that a never-seen link between two ASes really exists.
- **Observed Prefix's Routing Tree (OPRT)**: the tree formed by all the AS-PATHs that the vantage points use to reach a prefix, with the origin AS as its root.
- **Weighted Edit Distance (WED)**: measures how different two routing trees are by adding up the weights of the links that must be added, removed, or changed to turn one into the other.
- **Clustering**: groups the prefixes of the same origin AS that have similar routing trees; a new group that does not fit the existing ones is a possible anomaly.
- **Routing role embedding**: represents each AS as a numerical vector, so that ASes with a similar position and similar neighbors in the Internet have similar vectors.
- **Path difference**: a score of how much the roles of the ASes change between the old and the new path of a route; a high score means an unusual change.
- **Search for registered relationships**: looks in the IRR data for a chain of records that links the two ASes, or the prefix to its suspected origin; if it exists, the event is considered legitimate.
- **TLS key comparison (Cryptographic Assurance)**: checks whether a server in the prefix still presents the same public key as before the event; if so, the traffic is assumed to reach the legitimate owner.
- **Hijacking fingerprint (Pearson correlation)**: measures whether the observation points that receive the suspicious route are the same ones that can no longer reach the prefix; a value close to 1 indicates a hijacking.

### 7.4 Heuristic rules

A **heuristic** is a rule or weight designed by hand, based on how routing or attacks *usually* behave, that is used to select, confirm, or discard a suspicious event. It is not learned by a model, although its threshold may be computed from data. It can be wrong even when the data are correct, because legitimate events can break it and attackers can try to satisfy it.

| Heuristic | METIS | ARES | ARTEMIS | BEAM | HEAP | Argus |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Unseen routing elements | X | X | X | — | — | X |
| ASN validity | X | — | — | — | — | — |
| ASN and AS-PATH plausibility | X | — | — | — | — | — |
| Valley-free violation | X | X | — | — | — | — |
| AS geography | X | X | — | — | — | — |
| Link direction and common ASes | — | — | X | — | — | — |
| Routing tree similarity | — | X | — | — | — | — |
| Event extent | — | X | X | X | — | — |
| Event duration | — | X | — | — | — | X |
| Evidence of legitimacy | — | — | — | — | X | — |

**What each heuristic means**

- **Unseen routing elements**: something in the route has never been observed before, or is absent from the reference data, so it must be examined.
- **ASN validity**: an AS number that is not officially assigned should not appear on the Internet.
- **ASN and AS-PATH plausibility**: the path has features that are rare in normal routes or suggest a configuration mistake.
- **Valley-free violation**: the path breaks the usual commercial rules between customers, providers, and peers.
- **AS geography**: the position of the ASes makes a link or path more or less credible.
- **Link direction and common ASes**: a new link is more credible if it was also seen in the opposite direction, unless one AS could have forged both.
- **Routing tree similarity**: a new routing tree similar to a known normal one is considered legitimate.
- **Event extent**: the number of prefixes or observation points involved helps to separate attacks from normal changes or noise.
- **Event duration**: short-lived changes are ignored because they are often temporary instability.
- **Evidence of legitimacy**: the event is considered legitimate if there is a plausible relationship between the ASes, or between the prefix and its origin AS.


## 8. Heuristic rules and thresholds

For each threshold, the origin is one of the following:

- **Computed**: derived from data by the system.
- **Hardcoded, justified**: fixed, but supported in the paper by a test, an argument, or a citation.
- **Hardcoded, unjustified**: fixed, and the paper gives no reason for that value.
- **Operator-set**: chosen by whoever deploys the system.

### METIS

**Heuristics:**

*Type-1 rules (link with a new AS): one is enough to make the link suspicious.*

- **Reserved ASN**: the new ASN belongs to a reserved range.
- **Unregistered ASN**: the new ASN is not registered with any of the five RIRs.
- **Last hop**: the new ASN is not the last AS in the path; 97% of new ASes are stubs.

*Type-2 rules (link between known ASes, rejected by SEAL): each rule changes a suspicion score that starts from 0.*

- **AS-PATH length**: the number of unique ASes exceeds the threshold → +1.
- **Single-digit ASN**: the link is at the end of the path and contains a single-digit ASN → +1.
- **Edit distance**: the two ASNs differ by at most one edit → +1.
- **Loop**: the link is part of a loop → +1.
- **Valley-free violation**: the path violates the valley-free rule → +1.
- **Traffic detour**: the path leaves a country and then returns to it → +1.
- **Domestic link**: the link is the last one and connects ASes in the same country → −2.

**Thresholds:**

| Threshold | Value | Origin |
|---|---|---|
| SEAL prediction value | 0.8 | Hardcoded, justified: crossing point of precision and recall, but on the same evaluation data |
| Reliable link history | 6 months | Hardcoded, justified: knee point of the number of links |
| ASN edit distance | ≤ 1 | Hardcoded, justified: typing errors produce similar ASNs |
| Path length | 9 | Hardcoded, unjustified: twice the measured average (about 4.5), but the factor 2 is not explained |
| Rule scores | +1, −2 | Hardcoded, unjustified |
| Suspicion levels | > 0 high, 0 medium, < 0 low | Hardcoded, unjustified |

### ARES

**Heuristics:**

- **H1 – Partial edit distance**: only new links count in the comparison between OPRTs; if the distance is below θ, the clusters are merged.
- **H2 – Size of new cluster**: a new cluster with at least 10 prefixes is considered normal.
- **H3 – Historical information**: a cluster is legitimate if a normal OPRT of the past has a WED below θ.
- **H4 – Existing relationships**: a high-weight link that is absent from CAIDA or causes a valley-free violation keeps the event suspicious.
- **Link weights**: links that are rare, geographically long, close to the origin AS, or seen by many VPs count more.

**Thresholds:**

| Threshold | Value | Origin |
|---|---|---|
| Clustering threshold θ | Knee point + 4 MAD | Computed from the merge distances of the previous day; the factor 4 is hardcoded, unjustified |
| Main cluster / H2 | > 10 / ≥ 10 prefixes | Hardcoded, justified: larger groups are rare, and hijackings usually affect few prefixes |
| Frequency and geography weights | 0.6 and 0.4 | Hardcoded, justified: tested on six historical events, also used in the evaluation |
| Constants C1 and C2 | 1000 | Hardcoded, justified by reasoning, not tested |
| Factor in the depth penalty | 2 | Hardcoded, unjustified |
| Prefix stability | > 3 minutes | Hardcoded, justified: typical BGP convergence time |
| Snapshot interval | 5 minutes | Hardcoded, unjustified |
| Number of links examined in H4 | Not reported | The paper only says "higher-weighted links" |

### ARTEMIS

**Heuristics (only Type-N, N ≥ 2):**

- **Rule 1 – Reverse AS-link**: a new link is suspicious if the opposite direction is absent from the history.
- **Rule 2 – Common ASes**: if the reverse link is known, the new link is still suspicious when an AS that precedes it in all historical paths also appears in the new path.
- **Stage 2 (optional)**: after a waiting period, the reverse link is checked again; events seen by too few monitors can be ignored.

The other hijacking types use no heuristic: the announcement is compared with the operator's configuration.

**Thresholds:**

| Threshold | Value | Origin |
|---|---|---|
| Link history | 10 months | Hardcoded, justified: long enough to observe most backup routes |
| Stage 2 waiting period | 5 minutes | Default, justified by BGP convergence time; configurable by the operator |
| Minimum number of monitors | 2, 4, and 20 evaluated | Operator-set: the paper recommends no value |

### BEAM

**Heuristics:**

- **Minimum number of VPs**: an event is anomalous only if enough distinct VPs observe suspicious path changes.

There are no manual rules comparable to those of METIS and ARES: the main decision depends on the path difference.

**Thresholds:**

| Threshold | Value | Origin |
|---|---|---|
| Path difference th_d | Variable | Computed: knee point of the path differences of legitimate changes |
| Number of VPs th_v | Variable | Computed in a similar way |
| Reference period for th_d and th_v | 2 hours | Hardcoded, unjustified |

### HEAP

**Heuristics (each one is sufficient to consider the event legitimate):**

- **IRR inference**: a chain of IRR records links the two ASes (import, common organization, or common maintainer), or gives the origin AS the right to use the prefix.
- **Topology analysis**: in at least one suitable AS-PATH, the suspected attacker is downstream of the victim.

The third filter, *Cryptographic Assurance*, is not a heuristic: the event is legitimate if at least one TLS host in the prefix still presents the unique public key recorded before the event.

**Thresholds:**

HEAP has no numerical decision threshold: one valid piece of evidence is enough. BGP data every 2 hours and daily IRR data follow the publication intervals of the sources.

### Argus

**Heuristics:**

- **Origin Anomaly (OA)**: the origin AS is not in the prefix's history.
- **Adjacency Anomaly (AA)**: a pair of consecutive ASes is not in the history.
- **Policy Anomaly (PA)**: a triple of consecutive ASes is not in the history.
- **Correlation duration**: a hijacking is stable only if the correlation stays high for long enough.

OA, AA, and PA only select the events to examine. The decision depends on the correlation between BGP routes and the reachability of a live IP address in the prefix.

**Thresholds:**

| Threshold | Value | Origin |
|---|---|---|
| Pearson correlation μ | > 0.6 | Hardcoded, justified: tested on false positives only |
| Correlation duration T | ≥ 10 seconds | Hardcoded, justified: tested on false positives only |
| Observation window | 120 seconds | Hardcoded, justified: BGP often converges in less than 2 minutes |
| Sampling interval | 1 second | Hardcoded, justified by feasibility, not accuracy |
| Number of eyes | 40–80 per event | Minimum: hardcoded, justified by a test; maximum: hardcoded, unjustified |
| Removal of inactive entries | 2 months | Hardcoded, unjustified |

**In short:** only ARES and BEAM compute their main thresholds from data, and both keep hardcoded constants inside the calculation.

## PAPER

[1] C. Zhang, C. Miao, C. An, A. Hong, N. Wang, Z. Wang, J. Wang, “Metis: Detecting Fake AS-PATHs Based on Link Prediction,” *2023 IEEE Symposium on Computers and Communications (ISCC)*, pp. 656–662, 2023. [DOI: 10.1109/ISCC58397.2023.10218104](https://doi.org/10.1109/ISCC58397.2023.10218104).

[2] Y. Tao, C. Zhang, C. An, S. Zhuang, J. Wang, C. Miao, “Ares: Comprehensive Path Hijacking Detection via Routing Tree,” *34th USENIX Security Symposium*, pp. 803–821, 2025. [Paper](https://www.usenix.org/system/files/usenixsecurity25-tao.pdf).

[3] P. Sermpezis, V. Kotronis, P. Gigis, X. Dimitropoulos, D. Cicalese, A. King, A. Dainotti, “ARTEMIS: Neutralizing BGP Hijacking Within a Minute,” *IEEE/ACM Transactions on Networking*, vol. 26, no. 6, pp. 2471–2486, 2018. [DOI: 10.1109/TNET.2018.2869798](https://doi.org/10.1109/TNET.2018.2869798).

[4] Y. Chen, Q. Yin, Q. Li, Z. Liu, K. Xu, Y. Xu, M. Xu, Z. Liu, J. Wu, “Learning with Semantics: Towards a Semantics-Aware Routing Anomaly Detection System,” *33rd USENIX Security Symposium*, pp. 5143–5160, 2024. [Paper](https://www.usenix.org/conference/usenixsecurity24/presentation/chen-yihao).

[5] J. Schlamp, R. Holz, Q. Jacquemart, G. Carle, E. W. Biersack, “HEAP: Reliable Assessment of BGP Hijacking Attacks,” *IEEE Journal on Selected Areas in Communications*, vol. 34, no. 6, pp. 1849–1861, 2016. [DOI: 10.1109/JSAC.2016.2558978](https://doi.org/10.1109/JSAC.2016.2558978).

[6] X. Shi, Y. Xiang, Z. Wang, X. Yin, J. Wu, “Detecting Prefix Hijackings in the Internet with Argus,” *ACM Internet Measurement Conference (IMC)*, pp. 15–28, 2012. [DOI: 10.1145/2398776.2398779](https://doi.org/10.1145/2398776.2398779).
