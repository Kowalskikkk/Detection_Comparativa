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

 BEAM does not use a comparable set of manual filters.

## 8. Heuristic rules and thresholds

Logical conditions are also reported when no numerical threshold exists. Time windows and weights are operational parameters, not necessarily alarm cutoffs.

### METIS

**Reliable links:** union of the CAIDA AS Relationships datasets from the last 6 months.

**Type-1 rules** — a link is suspicious if any of the following conditions holds:

1. *Reserved ASN*: the new ASN belongs to a reserved ASN range.
2. *WHOIS registration*: the new ASN is not registered with any of the 5 RIRs.
3. *Last hop*: the new ASN is not the last AS in the path. The observation that more than 97% of new ASes are stub ASes motivates the rule but is not a threshold.

**Type-2 rules** — SEAL prediction value > 0.8: the link is accepted; otherwise, the confidence score is computed, starting from 0:

1. *AS-PATH length*: path length exceeds the predefined threshold → +1.
2. *Single-digit ASN*: the ASN on the right-hand side of the link consists of a single digit → +1.
3. *Edit distance*: the edit distance between the decimal representations of the ASNs is equal to 1 → +1.
4. *Loop*: the suspicious link is part of a loop in the AS-PATH → +1.
5. *Valley-free violation*: the path violates the valley-free rule → +1.
6. *Traffic detour*: the path contains a detour → +1.
7. *Domestic link*: the suspicious link is the final link in the path and connects ASes in the same country → −2.

The path length threshold, the quantitative criterion for the detour, and any confidence score cutoffs have not been verified.

### ARES

1. **H1 – Partial edit distance:** considers only the contribution of new links to the comparison between OPRTs. A merge occurs if the partial distance is below the clustering threshold θ; link removals alone do not contribute to the insertion cost.
2. **H2 – Size of new cluster:** a new cluster containing at least 10 prefixes is considered normal; this criterion relies on the assumption that policy changes often affect many prefixes.
3. **H3 – Historical information:** a cluster is classified as legitimate if a historical normal OPRT exists with a WED below θ.
4. **H4 – Existing relationships:** examines links with high weights. A link that is absent from the CAIDA dataset or causes a valley-free violation keeps the event classified as suspicious. The exact number of links to examine has not been verified.

**Thresholds and parameters:** θ = knee point + 4 MAD, computed from the merge distances of the previous day; main cluster containing more than 10 prefixes; snapshots every 5 minutes; prefix stability greater than 3 minutes. Route flap damping filters out unstable routes. For edge weights: constants C1 = C2 = 1000, link frequency 0.6 and geography (adjusted using ASRank) 0.4; the weight is further adjusted based on the number of VPs and the distance from the origin AS. These weights are not alarm thresholds.

### ARTEMIS

- **Local ground truth:** an announcement inconsistent with the authorized prefixes, origin ASes, or neighbor ASes is sufficient to detect the corresponding types of hijacking; no statistical cutoff is required.
- **Stage 1, Rule 1:** a new directed AS-link is suspicious if the reverse AS-link is absent from the historical data.
- **Stage 1, Rule 2:** if the reverse link is known, the common ASes to the left of the link in historical paths and in the new path are examined; a non-empty intersection keeps the event classified as suspicious.
- **Stage 2 (optional):** a waiting period of 5 minutes in the experiments and a minimum number of distinct monitors. The cutoffs of 2, 4, and 20 are alternative configurations evaluated in the paper.

**Historical window:** 10 months of link history. The local configuration and the two rules serve different purposes: the former verifies authorization, while the latter identify suspicious events based on observed paths.

### BEAM

There are no explicit heuristic filtering rules analogous to those of METIS and ARES. Decisions are based on the following thresholds:

- **Path difference threshold:** a path change is suspicious when the difference exceeds th_d.
- **VP threshold:** an event is anomalous when the number of distinct VPs observing suspicious changes exceeds th_v.
- **Sliding window / historical reference:** 2 hours in the evaluation; the two thresholds are derived from historical distributions using the knee point (kneed). They do not have universal numerical values.

The heuristics proposed as future work for persistent routes and legitimate MOAS events are not part of the detector evaluated in the paper.

### HEAP

**Strict subMOAS:** the more-specific prefix must be strictly contained within the parent prefix and satisfy the origin conflict condition defined in the paper.

**IRR:**

1. Business or administrative relationship between ASes: at least one suitable path must exist in the IRR graph (import, common organization, or common maintainer).
2. Right to use the prefix: at least one IRR path must exist that connects the prefix to its suspected origin AS through authorization relationships.

**Topology analysis:** at least one suitable AS-PATH in which the victim precedes the suspected attacker is sufficient, reading the path from left to right (monitor → origin). This is a topology-based condition for establishing legitimacy, not a general valley-free check.

**Cryptographic Assurance (SSL/TLS):**

1. Availability of at least one TLS host within the prefix whose public key was known before the event.
2. Uniqueness of the key in the ground truth (reuse on the same host for different protocols is allowed).
3. Exclusion of hosts involved in subMOAS events during ground truth collection.
4. Persistence of the event during the scan; measurements that cannot be attributed to the event are discarded.
5. Successful SSL/TLS handshake.
6. At least one public key remains unchanged compared to the ground truth: evidence of legitimacy according to the filter.

**Data collection parameters:** BGP snapshots every 2 hours in the experiment; daily IRR snapshots. These are not minimum hijacking duration thresholds. The percentages of events classified as legitimate and of unchanged keys reported in the results are not decision cutoffs.

### Argus

**Anomaly Monitoring Module (AMM):**

1. **Origin Anomaly (OA):** origin AS not present in the prefix's historical data.
2. **Adjacency Anomaly (AA):** consecutive AS pair not present in the historical data.
3. **Policy Anomaly (PA):** consecutive AS triple not present in the historical data.

Entries that have been inactive for more than 2 months are removed from the database. Anomalies verified as normal are added to the historical data.

**Live-IP Retrieving Module (LRM):** the IP address must belong to the anomalous prefix but not to any of its already announced more-specific prefixes. A currently reachable IP address is preferred; otherwise, the historically most active IP address is selected.

**Hijacking Identification Module (HIM):**

- **Fingerprint threshold:** Pearson correlation > 0.6.
- **Duration threshold:** Pearson correlation must remain above μ for at least 10 seconds to identify a stable hijacking.
- **Observation window:** 120 seconds after the anomaly.
- **Sampling interval:** 1 second for BGP and ping measurements.

The values μ = 0.6 and T = 10 s are the defaults reported in the paper. The number of eyes is a deployment parameter, not an alarm cutoff; 40 in the reference experimental configuration.

## PAPER

[1] C. Zhang, C. Miao, C. An, A. Hong, N. Wang, Z. Wang, J. Wang, “Metis: Detecting Fake AS-PATHs Based on Link Prediction,” *2023 IEEE Symposium on Computers and Communications (ISCC)*, pp. 656–662, 2023. [DOI: 10.1109/ISCC58397.2023.10218104](https://doi.org/10.1109/ISCC58397.2023.10218104).

[2] Y. Tao, C. Zhang, C. An, S. Zhuang, J. Wang, C. Miao, “Ares: Comprehensive Path Hijacking Detection via Routing Tree,” *34th USENIX Security Symposium*, pp. 803–821, 2025. [Paper](https://www.usenix.org/system/files/usenixsecurity25-tao.pdf).

[3] P. Sermpezis, V. Kotronis, P. Gigis, X. Dimitropoulos, D. Cicalese, A. King, A. Dainotti, “ARTEMIS: Neutralizing BGP Hijacking Within a Minute,” *IEEE/ACM Transactions on Networking*, vol. 26, no. 6, pp. 2471–2486, 2018. [DOI: 10.1109/TNET.2018.2869798](https://doi.org/10.1109/TNET.2018.2869798).

[4] Y. Chen, Q. Yin, Q. Li, Z. Liu, K. Xu, Y. Xu, M. Xu, Z. Liu, J. Wu, “Learning with Semantics: Towards a Semantics-Aware Routing Anomaly Detection System,” *33rd USENIX Security Symposium*, pp. 5143–5160, 2024. [Paper](https://www.usenix.org/conference/usenixsecurity24/presentation/chen-yihao).

[5] J. Schlamp, R. Holz, Q. Jacquemart, G. Carle, E. W. Biersack, “HEAP: Reliable Assessment of BGP Hijacking Attacks,” *IEEE Journal on Selected Areas in Communications*, vol. 34, no. 6, pp. 1849–1861, 2016. [DOI: 10.1109/JSAC.2016.2558978](https://doi.org/10.1109/JSAC.2016.2558978).

[6] X. Shi, Y. Xiang, Z. Wang, X. Yin, J. Wu, “Detecting Prefix Hijackings in the Internet with Argus,” *ACM Internet Measurement Conference (IMC)*, pp. 15–28, 2012. [DOI: 10.1145/2398776.2398779](https://doi.org/10.1145/2398776.2398779).
