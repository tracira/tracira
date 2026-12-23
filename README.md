<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Tracer Cheng. I make distributed systems agree, and golf balls stop going through walls.">
</p>

<p align="center">
  <a href="https://tracira.github.io"><b>🌐 Website</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/guoyueyangcheng/"><b>💼 LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://tracira.github.io/publications/"><b>📄 Papers</b></a>
</p>

## 🎮 Character sheet

```yaml
name:       Guoyueyang (Tracer) Cheng
class:      Software engineer, backend and distributed systems
multiclass: VR/MR game developer
base:       Master of Computer Science @ UIUC, expected May 2028
origin:     B.Sc. Computer Science, University of Nottingham (top 2%)
main_quest: Summer 2027 software engineering internship
```

## ⚔️ Boss fights

*Click a boss to see how it went down.*

<details>
<summary><b>👻 The golf ball that walked through walls</b></summary>
<br>

High-speed VR golf shots skipped straight past collision detection. Beaten with Rigidbody `MovePosition` and continuous collision detection, at Veer VR.
</details>

<details>
<summary><b>🐌 The 154 ms p99</b></summary>
<br>

My Raft store was waiting for heartbeats to replicate. Sending log entries immediately in per-follower batches and handling requests asynchronously took p99 from **154 ms to 8 ms** and throughput up **15x to 2,500 ops/s** at 16 concurrent clients.
</details>

<details>
<summary><b>💀 The leader that keeps dying (on purpose)</b></summary>
<br>

A Docker harness runs `kill -9` on the leader of a 3-node cluster. Median failover **375 ms** over 20 trials, and no stale reads in 5 runs under load.
</details>

<details>
<summary><b>🔁 The same search, over and over</b></summary>
<br>

Repeat queries were hammering the vector index in TalentAgent. A versioned Redis read-through cache with commit-safe invalidation took throughput from **300 to 1,200 req/s** in k6 load tests.
</details>

## 🗺️ Quest log

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/tracira/raft-kv-store"><img src="assets/raft.svg" width="100%" alt="Raft cluster diagram"></a>
      <br><b><a href="https://github.com/tracira/raft-kv-store">Distributed Key-Value Store</a></b><br>
      Raft in C++20: leader election, log replication and quorum commit over a custom RPC layer.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/tracira/TalentAgent"><img src="assets/talentagent.svg" width="100%" alt="Job postings turned into embeddings"></a>
      <br><b><a href="https://github.com/tracira/TalentAgent">TalentAgent</a></b><br>
      Semantic job matching: pgvector retrieval with skill-overlap re-ranking, FastAPI, Redis and Kafka.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/tracira/CritterEscape"><img src="assets/critterescape.jpg" width="100%" alt="CritterEscape escape room"></a>
      <br><b><a href="https://github.com/tracira/CritterEscape">CritterEscape</a></b><br>
      A two-player AR escape room for STEM learning, behind our IEEE VR 2026 paper.
    </td>
    <td width="50%" valign="top">
      <a href="https://play.unity.com/en/games/5d7116f5-5be9-46e6-ab80-e2842f0c97d9/5paw5bu65pah5lu25as5"><img src="assets/black-and-white.jpg" width="100%" alt="Black and White game"></a>
      <br><b><a href="https://play.unity.com/en/games/5d7116f5-5be9-46e6-ab80-e2842f0c97d9/5paw5bu65pah5lu25as5">▶ Black &amp; White (play it)</a></b><br>
      A co-op puzzle game built in 14 days: your own color is safe, the other one hurts.
    </td>
  </tr>
</table>

## 🌳 Skill tree

```mermaid
flowchart LR
  T((Tracer)) --> B[Backend]
  T --> D[Distributed systems]
  T --> C[Cloud and DevOps]
  T --> X[XR and games]
  B --> B1[Java · Spring Boot · Spring Cloud]
  B --> B2[Python · FastAPI]
  D --> D1[C++ · Raft · RPC · Protobuf]
  D --> D2[Kafka · RabbitMQ · Redis]
  C --> C1[AWS · Docker · Kubernetes]
  C --> C2[GitHub Actions · Prometheus · Grafana]
  X --> X1[Unity · C# · OpenXR · Meta SDK]
```

## 🏆 Achievements unlocked

- 📄 Co-first author at **IEEE VR 2026** and **ACM UIST 2025** (Adjunct)
- 🎓 Outstanding Graduate 2026 (Provincial Level)
- 🌟 Provost's List 2026, Dean's List 2024
