# Victor Tran

**Director of Engineering | High-traffic distributed systems, CDN, data platforms**
Ho Chi Minh City, Vietnam | (+84) 909 132 221 | baysao@gmail.com | [linkedin.com/in/baysao](https://www.linkedin.com/in/baysao)
GitHub: [baysao.github.io](http://baysao.github.io) | Work: [codelight.tech](https://codelight.tech) | Writing: [vu-code.blogspot.com](https://vu-code.blogspot.com/) | [vu-ai.blogspot.com](https://vu-ai.blogspot.com/)

**I build and lead the teams behind national-scale traffic: a telco-grade CDN connected to Vietnam's top three carriers, an ad platform serving 150M+ impressions a day across VnExpress, and cloud DNS, database and CDN services at VNG Cloud.**

Over 17 years I have moved from Unix kernel-level engineering at VNG to leading R&D for blockchain infrastructure at Codelight and data platforms at 9Pay. Since 2025 I have run Solabit as CEO and CTO, building trading and asset-tokenization platforms, and I am now looking to lead engineering organizations as a Director of Engineering. I write publicly about engineering and AI on my two blogs.

---

## Experience

### Solabit | CEO and CTO | Jan 2025 - Present

Solabit ([solabit.com](http://solabit.com)) is my company: domains, hosting, VPS, business email and digital-signature (CA) services, plus product engineering for fintech and asset-tokenization clients, including the Ho Chi Minh City International Financial Center and the AP Holding ecosystem. I lead a team of under 10 engineers.

**[VComex](https://github.com/baysao/vcomex), commodity derivatives trading platform**
- **Background:** Brokers trading on the Mercantile Exchange of Vietnam (MXV) need order entry, real-time risk checks and a brokerage and accounting back office that never loses a cent to floating-point error.
- **My responsibilities:** Designed the architecture and led the team that built the platform: Go order engine and services, Next.js web trading app and Flutter mobile app.
- **Action:**
  - Built the backend in Go on clean-architecture lines (domain, use case, adapter, delivery), with PostgreSQL via pgx and all money in `shopspring/decimal` and `NUMERIC(18,4)`.
  - Put risk checks and order routing on one core path and wrote benchmarks for it (`BenchmarkPlaceOrder`), measuring TPS and p50/p95/p99 latency.
  - Built the web trading app in Next.js and the mobile app in Flutter; Docker Compose runs the full local stack (PostgreSQL, Redis, Kafka, order engine, web).
- **Result:** Measured 5,000 TPS and P99 under 5 ms on the core order path; 178 Go test files.

**[rwa](https://github.com/baysao/rwa), tokenized urban and infrastructure bonds on Stellar Soroban**
- **Background:** The Ho Chi Minh City International Financial Center, a Solabit client, needs to issue urban and infrastructure bonds to institutional investors with zero compliance-violating transfers and an enforced public-debt ceiling.
- **My responsibilities:** Owned the client engagement and the architecture; designed and built the contracts, indexer and investor portals with the team.
- **Action:**
  - Wrote four Soroban contracts in Rust: issuance registry, compliance (KYC, jurisdiction rules, investor tiers), a bond token whose every transfer passes the compliance check, and coupon payout.
  - Built a Rust (Axum, sqlx) indexer that decodes contract events into PostgreSQL and serves a REST API and Prometheus metrics, plus unsigned-transaction builders so keys never touch the server.
  - Built four Next.js portals signing through the Freighter wallet; admin keys use 2-of-3 multi-sig.
- **Result:** Contracts deployed and portals live on Stellar testnet (`v0.1.0`); mainnet launch and the first tranche are in progress, after an external security audit.

**[vtradingview](https://github.com/baysao/vtradingview), hosted charting platform**
- **Background:** The TradeX charting tool needed Python, a terminal and a single browser's storage, so it could not be offered as a public service.
- **My responsibilities:** Rebuilt the server and shipped the hosted product.
- **Action:** Replaced the Python hub with a Rust (Axum, tokio, sqlx) server; added Google sign-in that syncs layouts, drawings and Pine scripts per user; wrapped the same site in a Tauri 2 desktop app.
- **Result:** Live at [vtradingview.com](https://vtradingview.com/hub.html).

**[HotCarMint](https://github.com/baysao/HotCarMint), vehicle ownership tokenization on Base L2**
- **Background:** A Solabit client needed one tamper-proof record of vehicle ownership and maintenance history, replacing fragmented paper titles that leave room for title fraud.
- **My responsibilities:** Designed and built the smart contracts and the web app.
- **Action:** Wrote three Solidity contracts: a vehicle NFT with hashed-VIN uniqueness checks, an atomic-swap escrow for peer-to-peer sales, and a service-history ledger that only authorized workshops can write to. Built the Next.js app (RainbowKit, wagmi) with a workshop portal, storing documents on IPFS.
- **Result:** All three contracts deployed on the Base Sepolia testnet.

**[WeChain](https://github.com/baysao/WeChain), private Layer 1 for the AP Holding ecosystem**
- **Background:** Five business units of the AP Holding ecosystem, a Solabit client, need one shared settlement and asset-issuance layer, on a closed network with near-zero fees.
- **My responsibilities:** Architecture and platform selection.
- **Action:** Compared Stellar, Hyperledger Besu, Cosmos SDK and Hyperledger Fabric; chose a private Stellar network (closed quorum, 4-of-5 threshold), with gates that fall back automatically to a database-first design if the operations spike or legal review fails.
- **Result:** Design approved; the system is in the design and operations-spike phase, with no production code yet.

### 9Pay | Research and Development Manager | Oct 2023 - Dec 2024

**Customer Data Platform (CDP) and Business Intelligence system**
- **Background:** Customer data at 9Pay, a payment company, sat across separate systems, so marketing and sales could not see one view of a customer, and reporting was slow to assemble.
- **My responsibilities:** Led an R&D team of 10 engineers; led the development of the CDP and designed and built the BI system.
- **Action:**
  - Centralized customer data from multiple sources into the CDP, working with cross-functional teams to streamline the data pipelines for processing and storage.
  - Built the BI layer on top of the integrated sources for real-time analytics and reporting.
  - Applied machine learning to the combined datasets to produce insights for the marketing and sales teams.
- **Result:** Delivered a single customer view across several million customer profiles and real-time reporting used by marketing and sales; performance work in parallel cut core system latency by 30% and improved scalability.

### Codelight | Technical Product Manager | Oct 2021 - Oct 2023

**MassbitRoute, Blockchain Distribution Network (BDN)**
- **Background:** Blockchain applications depend on RPC access to networks that are slow and unevenly distributed, which limits performance for dApps and users.
- **My responsibilities:** Owned the product and led a team of 8 engineers through development and rollout of MassbitRoute.
- **Action:**
  - Built a decentralized network that routes blockchain traffic through a global set of optimized servers in 3 regions.
  - In parallel, researched and built Layer 2 scaling solutions to raise transaction speed and lower cost.
- **Result:** Took MassbitRoute from design to a running decentralized distribution network for blockchain traffic, plus working Layer 2 prototypes.

### VNG Cloud | Senior Team Lead | Mar 2019 - Sep 2021

**vCDN, vDNS and Database as a Service**
- **Background:** VNG Cloud needed core managed services to compete as a local public cloud alongside the global providers.
- **My responsibilities:** Led a team of 8 engineers that built three of these services: vCDN, vDNS and DBaaS.
- **Action:**
  - vCDN: designed and deployed a virtual CDN with web acceleration, WAF security and efficient media streaming.
  - vDNS: built a scalable managed DNS service comparable to AWS Route 53.
  - DBaaS: implemented automated database provisioning and scaling on OpenStack Trove.
- **Result:** Shipped all three as production VNG Cloud services.

### SaoBacDau Digital Technologies | Technical Manager | Jan 2016 - Mar 2019

**Telco CDN platform and OTT streaming**
- **Background:** Vietnamese content providers needed low-latency, high-capacity delivery inside the country's carrier networks, and streaming costs were high.
- **My responsibilities:** Led development of the Telco CDN platform and the OTT streaming products with a team of 15 engineers.
- **Action:**
  - Designed a high-performance, low-latency architecture integrated with Vietnam's top three telecom providers, and optimized distributed caching.
  - Built real-time traffic analysis over high-volume logs and a monitoring and predictive analytics system to catch issues early.
  - Built a full HTML5 HLS player, interactive call-to-action video features, and P2P delivery to cut CDN cost.
- **Result:** Delivered the top telco-grade CDN in Vietnam, with the largest bandwidth and capacity in the market at the time (500 Gbps); P2P delivery reduced CDN cost by 20%.

### New Horizon Internet JSC | Technical Director, Advert System | Apr 2013 - May 2014

**Advertising system for Vietnam's second-largest search gateway**
- **Background:** The Wada search gateway needed one ad system across web and mobile products.
- **My responsibilities:** Designed the architecture and led execution, staying hands-on.
- **Action:** Integrated ads across Wada Portal, Wada Browser and Wada Wi-Fi maps; connected third-party networks such as Sofialys and Adwired; added SMS marketing with Gmobile.
- **Result:** Delivered a single ad platform across the gateway's web and mobile properties.

### FPT Online | Technical Team Lead | Apr 2012 - Nov 2013

**eClick.vn online advertising platform**
- **Background:** FPT Online needed its own ad management system for its largest group of sites, including vnexpress.net and ngoisao.net.
- **My responsibilities:** Designed the technical architecture and built the service backend; designed the core product workflow.
- **Action:** Built a high-performance, highly available ad-serving backend and shaped the product around how advertising networks actually sell and deliver inventory.
- **Result:** eClick.vn handled over 150 million impressions per day.

### Earlier experience (2009 - 2016)

- **Goldsun Focus Media, Technical Manager (2015 - 2016):** led a location-based WiFi marketing platform on Meteor and Node.js, with custom OpenWrt firmware for network performance and security.
- **VietbuzzAd, Technical Manager (2014 - 2015):** technical advisor and team lead for client sites including KFC Vietnam and CGV; built 1ClickFM, a leading social radio platform in Vietnam.
- **NCT Corporation (nhaccuatui.com), Technical Team Lead and Senior Systems Engineer (2010 - 2012):** led the NCTXu online payment system; built a song and video recommendation system on Hadoop, Hive and Gearman; ran media conversion and streaming, distributed storage (Lustre, Gluster, NFS), load balancing (HAProxy, Nginx) and Nagios-based automated monitoring and remediation.
- **VNG, Systems Engineer (2009 - 2010):** ran ZingChat systems including security and networking; built services in C and C++ on Unix kernel APIs (shared memory, semaphores, sockets).

---

## Skills

- **Leadership:** engineering and R&D management, hiring and growing teams, technical product ownership, architecture review
- **Systems:** high-load distributed systems, CDN and streaming, DNS, high availability, Linux/Unix performance tuning, networking and security
- **Data:** customer data platforms, BI and real-time analytics, Hadoop and Hive, applied machine learning
- **Fintech and blockchain:** trading systems and order routing, Stellar and Soroban smart contracts, Solidity on Base L2, tokenized assets and compliance
- **Languages:** Go, Rust, C/C++, Java, Python, JavaScript/TypeScript
- **AI tooling:** Anthropic certificates: AI Fluency Framework and Foundations, Claude 101, Claude Code 101, Claude Code in Action, Introduction to Agent Skills
- **Spoken languages:** Vietnamese (native), English, Russian

## Education

- Lomonosov Moscow State University: Specialist, Applied Mathematics and Computer Science (2003 - 2008)
- Ho Chi Minh City University of Natural Sciences: Physical Sciences (2001 - 2002)
