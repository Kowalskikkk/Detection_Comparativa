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

The papers do not use a common definition of a heuristic parameter. This comparison therefore distinguishes:

- **Input type:** information consumed by the detector (not by the evaluator alone).
- **Method:** algorithm that transforms input into a score, representation or piece of evidence.
- **Heuristic:** an explicit, manually designed rule or weighting assumption about normal or anomalous routing. A threshold can be data-derived even when the decision rule is handcrafted.
- **Decision threshold:** a numerical cutoff that affects the classification. Operating settings and trained neural-network parameters are listed separately, not counted as heuristic rules.

### 7.1 Overview

| System | Main input types | Detection method | Heuristic component |
|---|---|---|---|
| **METIS** | BGP paths, AS relationships, registration and AS attributes | Known-link lookup + SEAL link prediction | Type-1 and Type-2 rules |
| **ARES** | BGP paths from VPs, historical trees, AS relationships, ASRank and location | OPRT construction + WED + clustering | H1–H4 and handcrafted edge weighting |
| **ARTEMIS** | BGP updates, directed link history, operator configuration | Authorization checks + known-link lookup | Stage 1 and optional Stage 2 for Type-N, N ≥ 2 |
| **BEAM** | BGP paths, AS relationships, recent routing observations | Routing role embedding + path difference (DTW) | Adaptive score and VP-count gates; no named manual rule set |
| **HEAP** | Candidate alarms / subMOAS events, BGP, IRR and TLS measurements | IRR graph search + topology reasoning + TLS key comparison | Rule-based legitimacy inference |
| **Argus** | BGP updates, routing history, candidate live IPs and active measurements | Novelty checks + Pearson correlation | OA/AA/PA triggers and persistence gate |

### 7.2 Input types

X indicates that the information is used by the system itself. A dash means it is not an identified detector input. Sources used only for evaluation (e.g., ROAs for Argus validation) are excluded.

| Input type | Brief description | METIS | ARES | ARTEMIS | BEAM | HEAP | Argus |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
| BGP routing data | Prefix, origin ASN and AS-PATH from RIBs / updates; VP identity where required | X | X | X | X | X | X |
| Historical routing state | Previously observed paths, links, origins, trees or score distributions used as reference | — | X | X | X | — | X |
| CAIDA AS Relationships | Inferred AS adjacencies and business relationships (including historical links for METIS) | X | X | — | X | — | — |
| ASRank / AS attributes | AS hierarchy, rank, category or size used to characterize links | X | X | — | — | — | — |
| AS location | Country or geographical distance used to characterize paths or links | X | X | — | — | — | — |
| RIR registration | Registered and reserved ASNs, used to assess the validity of new ASNs | X | — | — | — | — | — |
| IRR | Registered AS/prefix and policy attributes; METIS uses auxiliary AS information, HEAP uses registry relationships as evidence | X | — | — | — | X | — |
| Operator configuration | Protected prefixes, authorized origins and neighbors supplied by the operator | — | — | X | — | — | — |
| External alarms | Candidate events from another detector; HEAP can also extract strict subMOAS candidates | — | — | — | — | X | — |
| TLS measurements / key history | Current and previously recorded public keys of TLS-enabled hosts | — | — | — | — | X | — |
| Candidate live IPs | Previously reachable hosts identified from traceroute and DNS data | — | — | — | — | — | X |
| Active reachability measurements | Ping responses from route servers and looking glasses, paired with their BGP routes | — | — | — | — | — | X |

METIS's six-month CAIDA reference is included under CAIDA AS Relationships rather than counted as a separate BGP-history input. AS attributes and IRR data can overlap; rows are information categories, not independent datasets.

### 7.3 Methods

| Method | Brief description | METIS | ARES | ARTEMIS | BEAM | HEAP | Argus |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Known routing element lookup | Compares observed links, origins or AS sequences with stored references | X | — | X | — | — | X |
| Local authorization comparison | Checks an announcement against operator-authorized prefixes, origins and neighbors | — | — | X | — | — | — |
| Link prediction (SEAL) | Learns to estimate the plausibility of an unseen link from the AS graph and node attributes | X | — | — | — | — | — |
| Observed Prefix's Routing Tree (OPRT) | Organizes observed paths for a prefix into a tree-like structure rooted at the origin AS | — | X | — | — | — | — |
| Weighted Edit Distance (WED) | Sums insertion, deletion and weight-change costs when comparing two OPRTs | — | X | — | — | — | — |
| Clustering | Groups prefixes of one origin AS with structurally similar OPRTs | — | X | — | — | — | — |
| Routing role embedding | Learns AS vectors that encode proximity and hierarchy from AS relationships | — | — | — | X | — | — |
| Path difference (DTW) | Aligns old and new AS-PATHs and measures routing-role changes | — | — | — | X | — | — |
| IRR graph search | Finds administrative/business or resource-authorization relationships linking the entities in an alarm | — | — | — | — | X | — |
| Topology reasoning | Examines the relative position of the victim and suspected origin in observed paths | — | — | — | — | X | — |
| Cryptographic assurance | Compares current TLS public keys with pre-event keys | — | — | — | — | X | — |
| Hijacking fingerprint | Correlates anomalous-route status and host reachability across observation points | — | — | — | — | — | X |

### 7.4 Heuristic rules

This matrix groups recurring heuristic assumptions by category, rather than counting individual implementation rules. Numerical gates and weighting assumptions can overlap with methods in Section 7.3; see Section 7.5 for the counting convention.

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


### 7.5 Number of heuristic rules and parameters

There is no meaningful single total: a handcrafted rule, an input feature, a cutoff, and a learned model parameter are different objects. Counts below are an analytical inventory, not counts claimed by the authors. A numerical gate can also belong to a named rule (e.g., ARES H2); do not add the columns to obtain a total.

| System | Explicit handcrafted rule families (count) | Heuristic weighting factors | Distinct numerical decision cutoffs (count) | Additional operational settings |
|---|---|---|---|---|
| **METIS** | **10**: 3 Type-1 + 7 Type-2 | 2 fixed score increments (+1, −2), applied across seven rules | **4**: SEAL 0.8; AS-PATH length 9; ASN edit distance 1; suspicion-score boundary 0 | Reliable-link history: 6 months |
| **ARES** | **4**: H1–H4 | **5** factors: link frequency, geographic distance, ASRank adjustment, VP count, depth from origin; coefficients 0.6/0.4, C1=C2=1000, depth factor 2 | **2** distinct values: adaptive θ (knee + 4 MAD) and cluster size 10 (different comparisons in main-cluster selection and H2) | Prefix stability 3 min; snapshots 5 min; H4 link selection count not reported |
| **ARTEMIS** | **2** Stage 1 rules; optional Stage 2 adds **2** checks (reverse-link recheck and monitor-count gate) | None | **1** optional cutoff: distinct monitor count (2, 4, 20 evaluated) | Link history 10 months; Stage 2 wait 5 min in evaluation |
| **BEAM** | **0** named manual filters of the METIS/ARES type; one explicit VP-count assumption | Proximity and hierarchy are learned, not manually fixed feature weights | **2**: adaptive path-difference and VP-count thresholds | 2-hour reference window in the evaluation; model training hyperparameters excluded |
| **HEAP** | **3** evidence-filter families (IRR, topology, TLS), of which **2** are heuristic inference families; IRR has two alternative evidence categories | None | **0** tunable numerical cutoffs; existence of valid evidence suffices | Collection intervals: BGP 2 h, IRR daily; TLS measurement availability |
| **Argus** | **3** novelty triggers (OA, AA, PA); stable-event persistence is classified under the numerical gates | None | **2**: correlation μ=0.6; duration T=10 s | Observation 120 s; sampling 1 s; 40 eyes in the reference experiment; history expiry 2 months |

Counts are based on the detailed rules in Section 8. The METIS length and suspicion-score settings and Argus eye-range details are inherited from the earlier comparison; where the accessible author materials do not expose the full experimental analysis, these values should be checked against the full papers before treating them as independently verified.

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

**In short:** ARES and BEAM derive their main decision cutoffs from observed data; the other systems primarily use fixed or operator-selected cutoffs, or evidence-based decisions without tunable numerical thresholds. BEAM retains fixed operational settings, while ARES also uses fixed constants in threshold computation.

## 9. Validation: real events and ground truth

Evaluation against observed BGP data is not automatically validation against confirmed hijacks. Known incidents, controlled experiments, synthetic positives, presumed benign events, and operator-verified alarms provide different levels of evidence.

| System | Real-world evidence and validation procedure | Additional data / experimental setup | Reported outcome and limitation |
|---|---|---|---|
| METIS [1] | 18 historical path-hijacking incidents; month-long replay of RIPE RIS rrc00 updates (November 2021) | 7,000 observed AS-PATHs from a November 2021 RIB, with synthetic misconfiguration, poisoning and forged-path cases | 7/18 historical incidents detected in the authors' slides; simulation precision and recall above 80% in the paper abstract. Approximately 80.2% fewer unseen links passed to verification; this is not an 80.2% gain in detection accuracy. |
| ARES [2, §5.1, Table 4; §5.2–5.5] | 12 historical incidents (Cho et al. dataset plus two 2022 events); e.g., Facebook 2011, Defcon 2008, Zayo and Amazon 2022. Match reported prefix and hijacker against replay alarms. Enzu 2015 is a route leak, not a confirmed malicious hijack. | RIS rrc00/rrc03 historical RIB + updates; 1,706 simulated positive scenarios and 1,706 sampled routing changes assumed benign; October 2024 deployment on rrc03 | 12/12 historical incidents flagged; sampled-negative FPR 1.06%; 1.49 billion updates processed in deployment. Reported deployment precision ~63% on assessed alarms, not directly comparable with synthetic recall. |
| ARTEMIS [3, §§III–V, VII] | Controlled experiments involving authorized PEERING testbed prefixes announced on the real Internet, with known legitimate and hijacker ASes. This is controlled ground truth, not a historical attack replay. | Type-0/1/2 testbed scenarios; historical public BGP data (March 2017) for potential false alarms; CAIDA topology simulations | Demonstrates detection and mitigation in real routing conditions and estimates visibility/alert trade-offs. Historical suspicious new links are not all independently labeled. |
| BEAM [4, evaluation and validation appendix] | 18 RouteViews datasets, each associated with a previously confirmed routing anomaly (including hijacks and route leaks); one-month live deployment at a large ISP | More than 11 billion announcements; subsequent alarm assessment using routing evidence and operational interpretation | All 18 known anomalies detected in the authors' benchmark; at most 5 false alarms per dataset; 497 true anomalies and 1.65 false alarms/day in ISP deployment. These are routing anomalies, not exclusively path hijacks. |
| HEAP [5, §V, Tables IV and X] | 14,050 unique strict subMOAS events observed in August 2015 (RouteViews Oregon); 85 external BGPmon alarms, 61 distinct cases covered by HEAP | IRR snapshots, event-specific AS topology and pre-event/current TLS keys; retrospective BGPmon validation has limited scan evidence | 7,998/14,050 events (56.93%) legitimized; 7/85 reported alarms identified as false positives. Unresolved events are not confirmed attacks, and recall for path hijacks is not measured. |
| Argus [6, authors' IMC slides 19–35] | Live monitoring from May 2011; operator contact in March–April 2012 (10 of 31 alarms confirmed, no objections); ROA and IRR cross-checks. Case studies include CERNET/CERNET-2 routing incident, traffic-engineering misconfiguration and policy violations. | ~40,000 anomalies, 220 stable hijackings reported; ROA subset 266 anomalies and IRR subset 3,988 anomalies | Reported FPR 0% on the ROA subset and 0.2% on the IRR subset, using μ=0.6, T=10 s and 40 eyes. These subset checks and confirmations are incomplete ground truth, not proof of global recall. Argus primarily detects reachability-disrupting events. |

The historical datasets differ in incident selection, event type and labeling. Results cannot be ranked as if they were measured on one common benchmark.

## 10. Ablation, parameter sensitivity and robustness

- **Component/feature ablation:** remove or add a rule, feature or evidence source; compare results with the complete system on the same data.
- **Parameter sensitivity:** change a cutoff or weight and measure the resulting change in effectiveness or cost.
- **Input robustness:** deliberately degrade a reference or observation dataset while holding events and labels fixed, e.g., remove observations, corrupt labels or inject missingness/noise.
- **Scenario coverage:** evaluate different real or simulated event types. This tests generalization across scenarios but does not, by itself, establish robustness to input corruption.

Detection effectiveness (precision, recall, FPR, false alarms) is separate from computational/operational efficiency (latency, CPU, RAM, verification overhead).

### 10.1 Effect of changing or removing components and parameters

| System | Experiment in the original work | Effect on detection / workload | What is not established |
|---|---|---|---|
| METIS [1] | SEAL cutoff sensitivity; comparisons against unseen-link monitoring. Author presentation reports performance around the 0.8 cutoff. | ~80% classification accuracy/recall at the chosen cutoff in the crafted Type-2 evaluation; ~80.2% reduction in links passed on for verification in the November 2021 replay. | No isolated leave-one-rule-out result for the 10 rules verified in the accessible sources. The link-prediction test is not a measurement of every rule's marginal effect. |
| ARES [2, §4.2 Table 3; §5.1 Table 4] | Nine frequency/geography weight combinations; counts candidates filtered by H1–H4 in historical replay. | At 0.1/0.9: 5/6 incidents, 53 alarms; 0.6/0.4: 6/6, 108 alarms; 0.9/0.1: 6/6, 128 alarms. H4 removes the most candidates (211 summed over Table 4 rows). | Filter counts are not an independent removal experiment: rules may interact. The weight tuning uses historical cases also involved in evaluation; Table 3 also reports 6/6 at 0.3/0.7 and 0.4/0.6, so the chosen ratio is not demonstrated to be globally optimal. |
| ARTEMIS [3, §V-D, Fig. 4] | Before/after Stage 1, optional Stage 2, different visibility cutoffs, public monitor history vs local router history. | With 2, 4 and 20 monitors required, respectively 83%, 94% and 97% of origin ASes would receive at most one monthly alert in the studied trace. Higher cutoffs reduce alerts but can lose low-visibility attacks; Stage 2 adds delay. | Alert reduction alone does not measure precision on a fully labeled dataset. No independent ablation of each Stage 1 rule verified. |
| BEAM [4] | Replaces the path-comparison/representation method with baselines under a common alarm aggregator (edit distance, Jaccard, LINE, MARINE, node2vec, SDNE, AP2Vec and others). | BEAM detects all 18 confirmed benchmark events; baseline methods miss events or generate more alarms. | Method substitution is not leave-one-feature-out ablation of proximity, hierarchy or either decision gate. External threshold sensitivity is documented below. |
| HEAP [5, §V-B, Table IV] | Runs IRR, topology and TLS filters separately and reports their overlap and exclusive contributions. | Combined 7,998 legitimized events; unique contributions IRR 3,660, topology 749, TLS 1,244. Removing any one filter reduces legitimization coverage (see below). | Not a controlled attack recall experiment; legitimate-event coverage is not hijack precision or recall. |
| Argus [6] | Correlation/duration cutoff and observation-point count influence false-positive evaluation; reference configuration μ=0.6, T=10 s, 40 eyes. | The authors' slides report the subset FPRs in §9 for the reference configuration. | Full sensitivity curves and isolated OA/AA/PA ablation could not be independently retrieved from the accessible project page and slides. |

**ARES — rule contribution (derived from Table 4):** sums of filtered candidates across the 12 reported event rows: H1 = 36; H2 = 25; H3 = 91; H4 = 211. These totals count filtering outcomes, not unique false positives, and may include overlapping observation periods.

**HEAP — estimated effect of removing one filter (derived from §V-B):** with a union-of-evidence decision and the same events, removing a filter eliminates exactly its exclusively legitimized cases, assuming the remaining outputs do not change.

| Configuration | Legitimized events | Share of 14,050 events |
|---|---:|---:|
| All filters | 7,998 | 56.93% |
| Without IRR | 4,338 | 30.88% |
| Without topology | 7,249 | 51.59% |
| Without TLS | 6,754 | 48.07% |

This calculation is not a new experiment, and failure to legitimize is not equivalent to detecting an attack.

**Independent comparison:** ARES also evaluates BEAM with its automatic thresholds versus adjusted thresholds (§5.2, Tables 5–7 and Appendix B). Adjusting both BEAM thresholds improves recall in many simulated scenarios, but sampled-negative FPR rises from 0.88% (15 alarms) to 4.75% (81 alarms). This is separate evidence from the original BEAM paper; it shows sensitivity to threshold selection and dataset transfer, not noise robustness.

### 10.2 Robustness under input perturbation

| System | Perturbation of input data tested? | Experimental evidence / limit |
|---|---|---|
| METIS | Not verified | Synthetic alterations of AS-PATHs create labeled anomaly cases. This tests detection on different attack scenarios, not controlled corruption of the reference graph or loss of VP data while retaining the same labeled events. |
| ARES | Not verified as controlled input degradation | §5.2 varies event scenarios and mixes simulated positive routing trees with real routing data. The authors use MAD to stabilize their threshold against noise; an explicit controlled missing-link, label-noise or VP-dropout experiment was not identified in the paper. |
| ARTEMIS | Partial — observation source variation | §§III–V compare visibility from different monitoring services and use simulation to study the addition of local router information. This tests reliance on observation coverage, not a systematic random corruption/dropout experiment. |
| BEAM | **Yes — explicit reference-graph perturbation** | Four strategies: random label flips and deletions (R1/R2); label flips and deletions targeting low-visibility AS relationships (W1/W2). Models are retrained separately, five runs per setting, 95% confidence intervals. At 20% corruption, at least 17/18 known events are detected and fewer than 40 false alarms are reported across the benchmark. [4, robustness evaluation] |
| HEAP | Not verified as controlled input degradation | §V studies real variation in IRR coverage/record availability and the contribution of independent filters. No systematic injection of corrupted IRR records, missing keys or measurement errors was identified. |
| Argus | Not verified as controlled input degradation | Correlation is designed to tolerate inconsistent observations and the authors evaluate operator/registry cross-checks. The accessible presentation and project page do not establish a controlled loss, delay or corruption experiment. |

The BEAM result applies to AS-relationship data used to train the model, not to arbitrary corruption of live BGP updates or biased selection of RouteViews/RIPE RIS collectors. The distinction matters for path-hijacking detection under partial visibility.

## 11. Proposed common robustness evaluation (future work)

These experiments are proposed, not reported results. Use the same fixed labeled event benchmark, the same time-separated training and test periods, and preserve the original detector configurations as baselines.

| Test | Perturbation / ablation | Question |
|---|---|---|
| Rule / feature ablation | Remove one heuristic, scoring factor or evidence source at a time; additionally evaluate the unfiltered baseline | Which component contributes to detection and verification cost? |
| Threshold sensitivity | Sweep each cutoff independently and selected interactions; calibrate on training/validation data only | Is effectiveness stable around the operating point? |
| Random VP dropout | Remove 10%, 20%, 30% and 50% of observations; repeat with multiple seeds | How sensitive is detection to missing observations? |
| Structured VP dropout | Remove collectors or groups by geographic region, AS hierarchy or observation coverage | Does collector bias affect recall or produce additional false alarms? |
| AS graph corruption | Delete or add a controlled percentage of edges, or flip relationship labels; keep events fixed | How sensitive are topology-based features and embeddings to incomplete or incorrect reference graphs? |
| Temporal degradation | Drop or delay a controlled percentage of BGP updates; preserve within-stream order where relevant | How much does missing or delayed information affect accuracy and detection latency? |
| Data-plane degradation (HEAP / Argus) | Remove a controlled percentage of probe results or key observations in offline replay | How much does unavailable active evidence affect classification and abstention? |

Report event-level precision, recall, F1, FPR on labeled benign events, false alarms per day, detection latency, processing time, memory, and verification load. For HEAP, use legitimacy coverage and false legitimization rate on independently labeled alarms rather than treating unverified alarms as detected attacks. Report mean and variability across repeated runs; separate event coverage from classification performance and avoid using test labels to tune thresholds.

**Relevance to path-hijacking research:** a detector can be robust across attack types but fragile to incomplete routing visibility. Structured collector dropout, in addition to random dropout, is needed to evaluate bias-sensitive methods.

### Evaluation source notes

- [1] [METIS author's conference presentation, May 2023](https://www.cgtf.net/wp-content/uploads/2023/07/Detecting-Fake-AS-PATHs.pdf) and [publication abstract](https://research-information.bris.ac.uk/en/publications/metis-detecting-fake-as-paths-based-on-link-prediction/). Full published text was not independently retrieved for this revision.
- [2] [ARES full paper](https://www.usenix.org/system/files/usenixsecurity25-tao.pdf), §§4.2, 5 and Appendix B.
- [3] [ARTEMIS full paper](https://publications.ics.forth.gr/_publications/08481500.pdf), §§III–V and VII.
- [4] [BEAM publication](https://www.usenix.org/conference/usenixsecurity24/presentation/chen-yihao), [authors' arXiv preprint](https://arxiv.org/abs/2402.16025); robustness and baseline-comparison results checked against indexed full-text passages from the preprint; the publisher PDF could not be independently opened in this revision.
- [5] [HEAP author manuscript](https://www.leitwert.net/static/pdf/JSAC.2016.2558978.pdf), §V.
- [6] [Argus authors' IMC presentation](https://rma.cs.tsinghua.edu.cn/argus.pdf) and [project methodology](https://rma.cs.tsinghua.edu.cn/argus/). Full ACM paper was not independently retrieved; unverified tests are not labeled absent.

## PAPER

[1] C. Zhang, C. Miao, C. An, A. Hong, N. Wang, Z. Wang, J. Wang, “Metis: Detecting Fake AS-PATHs Based on Link Prediction,” *2023 IEEE Symposium on Computers and Communications (ISCC)*, pp. 656–662, 2023. [DOI: 10.1109/ISCC58397.2023.10218104](https://doi.org/10.1109/ISCC58397.2023.10218104).

[2] Y. Tao, C. Zhang, C. An, S. Zhuang, J. Wang, C. Miao, “Ares: Comprehensive Path Hijacking Detection via Routing Tree,” *34th USENIX Security Symposium*, pp. 803–821, 2025. [Paper](https://www.usenix.org/system/files/usenixsecurity25-tao.pdf).

[3] P. Sermpezis, V. Kotronis, P. Gigis, X. Dimitropoulos, D. Cicalese, A. King, A. Dainotti, “ARTEMIS: Neutralizing BGP Hijacking Within a Minute,” *IEEE/ACM Transactions on Networking*, vol. 26, no. 6, pp. 2471–2486, 2018. [DOI: 10.1109/TNET.2018.2869798](https://doi.org/10.1109/TNET.2018.2869798).

[4] Y. Chen, Q. Yin, Q. Li, Z. Liu, K. Xu, Y. Xu, M. Xu, Z. Liu, J. Wu, “Learning with Semantics: Towards a Semantics-Aware Routing Anomaly Detection System,” *33rd USENIX Security Symposium*, pp. 5143–5160, 2024. [Paper](https://www.usenix.org/conference/usenixsecurity24/presentation/chen-yihao).

[5] J. Schlamp, R. Holz, Q. Jacquemart, G. Carle, E. W. Biersack, “HEAP: Reliable Assessment of BGP Hijacking Attacks,” *IEEE Journal on Selected Areas in Communications*, vol. 34, no. 6, pp. 1849–1861, 2016. [DOI: 10.1109/JSAC.2016.2558978](https://doi.org/10.1109/JSAC.2016.2558978).

[6] X. Shi, Y. Xiang, Z. Wang, X. Yin, J. Wu, “Detecting Prefix Hijackings in the Internet with Argus,” *ACM Internet Measurement Conference (IMC)*, pp. 15–28, 2012. [DOI: 10.1145/2398776.2398779](https://doi.org/10.1145/2398776.2398779).
