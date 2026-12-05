# Hi, I'm Kiran | Senior C++ Software Engineer

**Real-Time Systems | Localization | HD Maps | Root Cause Analysis**

Senior Software Engineer specializing in C++ for real-time, sensor-driven systems. I build and debug C++ software for localization and map-based workflows, and I investigate complex failures across large codebases, from sensor inputs to system-level behavior.

[GitHub](https://github.com/obilisettyravi) | [Public projects](https://github.com/obilisettyravi?tab=repositories)

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat&logo=cmake&logoColor=white)
![GCC](https://img.shields.io/badge/GCC-A42E2B?style=flat)
![Clang](https://img.shields.io/badge/Clang-262D3A?style=flat&logo=llvm&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

## Current Role & Experience

**Senior Software Engineer | C++ Development**

- **Real-time sensor data and localization:** C++ development on a precise localization framework (PLF) fusing GPS, odometry and related signals into vehicle pose.
- **Geospatial and map software:** C++ work on HD-map reading and map-query workflows (HERE, OpenDRIVE/XODR, ADASIS v3, Atlas), including coordinate frames and map-data consumption.
- **Root cause analysis:** Debugging C++ behavior, signal and timing inconsistencies, map-related defects and vehicle-test failures.
- **Validation:** Vehicle testing and simulation with CarMaker, Hardware-in-the-Loop (HiL) and Software-in-the-Loop (SiL), in an ADAS and autonomous-driving context.

## Technical Expertise

| Area | Focus |
| :--- | :--- |
| C++ language | C++14, templates and generic programming, RAII, move semantics, exception safety, const-correctness, iterators, header-only library design |
| Memory and performance | Custom allocators (arena, object pool), placement new and object lifetime, cache-friendly layouts (CSR, open addressing), benchmarking, complexity analysis |
| Data structures and algorithms | STL containers and allocators, Robin Hood hash map, k-d tree, ring buffer, Dijkstra, A*, Tarjan SCC, Kruskal MST, union-find |
| Systems | Real-time and sensor-driven software, large codebases, automotive (ADAS, autonomous driving) |
| Localization and geospatial | Localization, GPS and odometry inputs, sensor fusion (Extended Kalman Filter), coordinate transforms (WGS84, ECEF, ENU), HD maps, spatial indexing |
| Map data | HERE, OpenDRIVE (XODR), ADASIS v3, Atlas |
| Debugging | Root cause analysis, failure triage, log and signal analysis, regression testing |
| Test environments | Vehicle testing, CarMaker, HiL, SiL |
| Quality and tooling | Unit and randomized model-based testing, ASan and UBSan, CMake, GCC, Clang, GitHub Actions CI, Git |
| Additional skills | Python, SQL/SQLite, pandas, NumPy, scikit-learn, FastAPI, retrieval-augmented generation (RAG), Docker |

PLF = Precise Localization Framework; ODOM = odometry; HERE = HERE HD map data; XODR = OpenDRIVE road-network file format (ASAM); ADASIS v3 = standard interface for streaming map data (the map horizon) to ADAS functions.

## C++ Projects

Header-only C++14 libraries with unit tests checked against reference implementations, benchmarks with measured results, CMake builds, and GitHub Actions CI (GCC and Clang, with and without ASan/UBSan). Each README documents design decisions and limitations.

### [cpp-graph-routing](https://github.com/obilisettyravi/cpp-graph-routing)

CSR graph with Dijkstra, A\*, bidirectional Dijkstra, topological sort, Tarjan SCC, and Kruskal MST.

- **Verification:** Cross-checked against Bellman-Ford, Prim, and brute-force reachability on seeded random graphs; edge cases include cycles, zero weights, and a 200,000-node chain.
- **Measured:** On a 600x600 grid (360k nodes), A\* settled about 2.5x fewer nodes than Dijkstra and ran about 2.1x faster (22 ms vs 47 ms average).

### [cpp-geoindex](https://github.com/obilisettyravi/cpp-geoindex)

WGS84 geodesy (haversine, ECEF, local ENU) and a balanced implicit k-d tree with nearest, k-nearest, and radius queries.

- **Verification:** Query results compared with brute force; geodesy checked against known values and round trips.
- **Measured:** 200,000 points, 0.5 us per nearest-neighbor query vs 180 us brute force.

### [cpp-sensor-replay](https://github.com/obilisettyravi/cpp-sensor-replay)

Timestamped GPS and odometry stream merging, CSV ingestion with malformed-input handling, and an Extended Kalman Filter for pose fusion.

- **Verification:** Tie-ordering, out-of-order and NaN timestamp rejection, and covariance symmetry are tested.
- **Measured:** On simulated data, fusion reduced position RMSE to about 1.8-2.4 m versus 4.2-4.5 m for raw GPS; odometry alone drifted to about 170 m.

### [cpp-containers](https://github.com/obilisettyravi/cpp-containers)

Robin Hood flat hash map, small-buffer vector, ring buffer, and arena and object-pool allocators.

- **Verification:** Randomized tests against `std::vector`, `std::deque`, and `std::unordered_map`; adversarial hash collisions; live-instance counting for leaks and double destruction; exception-safety and aliasing tests.
- **Measured:** Hash map insert 2.9x and erase 5.6x faster than `std::unordered_map` on 1M keys. Allocator gains are inflated by a slow `malloc` on the test toolchain, as documented in the repo.

## Additional Skills: Python, Data and AI

Beyond C++, I work with Python for data pipelines, analytics, and applied machine learning. These projects complement my systems work, for example for analyzing logs and signals and prototyping tools.

<details>
<summary>Python, data, and AI projects</summary>

### [Data & AI Platform](https://github.com/obilisettyravi/capstone-project)

A modular Python capstone covering data ingestion, analytics, predictive modeling, and a document-grounded support API.

- **Engineering scope:** SQLite data pipeline, preprocessing and model comparison, and a FastAPI retrieval-augmented generation (RAG) service.
- **Review points:** Module boundaries, documented design decisions, Docker configuration, and cross-module verification scripts.
- **Stack:** Python, SQLite, scikit-learn, FastAPI, ChromaDB, LangGraph, Docker.

### [API Security Exercise](https://github.com/obilisettyravi/api-security-project)

A Python API-client exercise focused on credential handling, error handling, and privacy-aware logging.

- **Engineering scope:** External API integration and documented security considerations.
- **Review points:** Configuration handling and failure-path design.

### [TrendPulse Data Pipeline](https://github.com/obilisettyravi/trendpulse-oravikiran)

A four-stage Python project for collecting, cleaning, analyzing, and visualizing trending data.

- **Engineering scope:** Separation of collection, processing, analysis, and visualization.
- **Stack:** Python, pandas, NumPy.

## Selected Project Achievements

- Organized the [capstone](https://github.com/obilisettyravi/capstone-project) into data-pipeline, analytics, and support-assistant modules with documented interfaces and execution steps.
- Included a persisted preprocessing/model pipeline and a document-retrieval API in the capstone's published implementation.
- Published [TrendPulse](https://github.com/obilisettyravi/trendpulse-oravikiran) as a staged workflow with separate Python scripts for each processing step.

</details>
