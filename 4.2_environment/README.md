# REPORT — Environmental Impacts of Data Centres & Digital Platforms

**Case A: Microsoft Azure**  
**Case B: Netflix**

## 1. Executive Summary

This report examines the environmental impacts of Microsoft Azure as a data-centre operator and Netflix as a digital platform. Both companies depend on digital infrastructure, but their environmental challenges differ. Microsoft faces significant electricity consumption, carbon emissions and water demands from operating data centres. Its 2025 environmental data shows that its Scope 2 location-based emissions reached approximately 12 million metric tonnes of CO₂e in FY25 [1]. Netflix, meanwhile, relies on cloud infrastructure and content delivery networks to provide streaming services worldwide. Its 2024 ESG report shows that streaming infrastructure and data-centre providers account for a relatively small proportion of its overall carbon footprint [3].

The most impactful improvement for Microsoft would be expanding carbon-free electricity directly onto the grids serving its data centres. Netflix should introduce carbon-aware scheduling for non-urgent computing tasks. Both improvements could reduce environmental impacts without significantly affecting service performance.

## 2. Case A — Data-centre operator: Microsoft Azure

### 2.1 What they report (energy, carbon by scope, water)

Microsoft operates a global network of data centres supporting Azure cloud computing, artificial intelligence and other digital services.

According to Microsoft's 2026 Environmental Data Fact Sheet, covering FY25:

- **Scope 1 emissions:** Approximately 170,887 metric tonnes of CO₂e. These come from direct sources such as fuel combustion and refrigerant leakage [1].

- **Scope 2 emissions (location-based):** Approximately 12,030,556 metric tonnes of CO₂e. These emissions reflect the average carbon intensity of the electricity grids supplying Microsoft's operations [1].

- **Scope 2 emissions (market-based):** Approximately 2,707,428 metric tonnes of CO₂e. This figure reflects Microsoft's electricity purchasing arrangements and applicable contractual instruments [1].

- **Scope 3 emissions:** Approximately 17.4 million metric tonnes of CO₂e under Microsoft's FY25 reporting methodology. These include indirect emissions from purchased goods, construction materials, transportation and other activities [1].

- **Renewable energy:** Microsoft reported matching 100% of its annual electricity consumption with renewable energy in FY25. It is also investing in additional carbon-free electricity to support its growing infrastructure [2].

- **Water consumption:** Microsoft reported approximately 8.17 million cubic metres of water consumption in FY25 [2].

- **Water efficiency:** Microsoft reported a 25% reduction in global data-centre Water Usage Effectiveness (WUE) compared with its FY22 baseline [2].

Microsoft also has a commitment to become carbon negative and water positive by 2030 [2].

### 2.2 LB vs MB in practice

Location-based (LB) emissions measure electricity emissions using the average carbon intensity of the electricity grid in the location where the electricity is consumed. Market-based (MB) emissions consider electricity purchasing agreements, renewable energy certificates and other contractual arrangements.

LB is particularly important for engineering decisions because it shows the actual carbon intensity of the electricity grid supplying a data centre. Engineers can use this information when choosing data-centre locations and deciding when to run energy-intensive workloads.

Microsoft provides an Azure Carbon Optimisation tool that allows customers to monitor emissions across subscriptions, resources and geographical locations. It also provides recommendations for reducing emissions by identifying inefficient or underused resources [4].

### 2.3 Risks and trade-offs (grid and water)

Microsoft must balance the environmental impact of its data centres with performance, reliability and customer requirements. Locating data centres close to customers reduces latency, but the nearest region may not have the cleanest electricity supply. Moving workloads to regions with lower-carbon electricity can reduce emissions, although network distance and processing requirements must be considered.

Water is another important concern because data centres generate substantial heat that must be removed to protect equipment. Evaporative cooling can be effective at reducing temperatures but consumes freshwater. Air-based and alternative liquid-cooling systems can reduce direct water consumption, although their electricity requirements and overall efficiency must also be considered. Water demand may increase during particularly hot periods when cooling systems work harder. This can place additional pressure on communities already experiencing water shortages. The International Energy Agency highlights the growing environmental importance of data-centre electricity and water consumption [5].

## 3. Case B — Digital platform: Netflix

### 3.1 What's public (policies, metrics)

Netflix is a global streaming platform that relies on digital infrastructure to deliver films, television programmes and other content to millions of viewers.

According to its 2024 Environmental, Social and Governance (ESG) Report:

- **Scope 1 emissions:** 50,488 metric tonnes of CO₂e in 2024 [3].

- **Scope 2 emissions (location-based):** 40,684 metric tonnes of CO₂e in 2024 [3].

- **Scope 2 emissions (market-based):** Zero metric tonnes of CO₂e in 2024, according to its reported electricity accounting [3].

- **Scope 3 emissions (location-based):** 1,037,952 metric tonnes of CO₂e in 2024 [3].

- **Total emissions (location-based):** 1,129,124 metric tonnes of CO₂e in 2024 [3].

- **Renewable electricity:** Netflix reported matching 100% of its global purchased electricity with renewable electricity in 2024 [6].

Netflix also works with industry organisations to understand and reduce the environmental impacts associated with digital entertainment and streaming.

An important finding from its ESG report is that streaming delivery infrastructure and data-centre providers accounted for only 4% of its total emissions across all scopes in 2024. Corporate operations and procurement accounted for 55%, while production accounted for 41% [3].

This demonstrates that Netflix's environmental impact extends beyond the electricity used to stream films and television programmes.

### 3.2 Operational realities and carbon-aware opportunities

Netflix's main digital workload involves delivering video content to viewers through data centres, cloud infrastructure and content delivery networks (CDNs). These systems must operate reliably to provide smooth playback and minimise buffering.

One realistic opportunity is to introduce carbon-aware scheduling for non-urgent background computing tasks. For example, Netflix could schedule analytics, internal data processing and other flexible workloads to run in geographical regions or periods when electricity has a lower carbon intensity.

This would reduce location-based emissions without changing the streaming experience for customers. Video playback and other time-sensitive services would continue operating normally.

The International Energy Agency explains that data-centre electricity demand is growing rapidly, making energy efficiency and improved electricity management increasingly important [5].

### 3.3 Water awareness

Netflix relies on third-party cloud providers and content delivery infrastructure rather than operating a comparable global first-party data-centre network to Microsoft. Its streaming infrastructure therefore has an indirect relationship with data-centre water consumption.

Water may be consumed by the facilities and electricity-generation systems supporting its digital services. Data centres located in water-stressed regions may create additional pressure on local water supplies, particularly during hot weather when cooling demand increases.

Netflix does not provide a sufficiently detailed platform-specific WUE figure in its 2024 ESG report. It should work with its infrastructure providers to disclose the geographical location of relevant facilities, water consumption, WUE and peak-day water demand.

## 4. Two Concrete Recommendations

### Recommendation for Microsoft Azure

Microsoft should expand the use of additional carbon-free electricity in the geographical regions where its data centres operate. It should prioritise regions with high location-based emissions and publish more detailed information about electricity consumption and carbon intensity. Microsoft should also continue investing in water-efficient cooling technologies and publish regional WUE and peak-day water consumption figures. These improvements would help reduce environmental pressure while supporting the continued expansion of cloud computing and artificial intelligence.

### Recommendation for Netflix

Netflix should introduce carbon-aware scheduling for non-urgent computing activities, including background analytics and internal data processing. These workloads could be moved to periods or geographical regions where electricity has a lower carbon intensity. Netflix should also improve its reporting by requesting more detailed environmental information from its cloud and data-centre providers, particularly regarding water consumption. This approach would help Netflix reduce indirect environmental impacts without affecting video quality, playback performance or customer experience.

## References

1. Microsoft (2026). *Environmental Data Fact Sheet*. FY25 greenhouse gas emissions data.  
   https://www.microsoft.com/en-us/corporate-responsibility/topics/sustainability/report/

2. Microsoft (2026). *Environmental Sustainability Report*. Water, renewable energy and data-centre sustainability information.  
   https://www.microsoft.com/en-us/corporate-responsibility/topics/sustainability/report/

3. Netflix (2025). *2024 Environmental, Social and Governance Report*. Carbon footprint and emissions by business activity.  
   https://s22.q4cdn.com/959853165/files/doc_downloads/2025/6/2024-Netflix-Environmental-Social-Governance-Report.pdf

4. Microsoft Learn. *Carbon Optimisation in Azure*.  
   https://learn.microsoft.com/en-us/azure/carbon-optimization/overview

5. International Energy Agency (2025). *Energy and AI*.  
   https://www.iea.org/reports/energy-and-ai

6. Netflix. *Environmental, Social and Governance Reports*.  
   https://ir.netflix.net/governance/ESG/

## Glossary

- **LB (Location-Based):** Measures emissions using the average electricity-grid carbon intensity in a particular geographical location.
- **MB (Market-Based):** Measures emissions using electricity purchasing agreements and contractual energy arrangements.
- **WUE (Water Usage Effectiveness):** Measures the amount of water used by a data centre relative to the energy consumed by its IT equipment.
- **Scope 1:** Direct emissions from sources owned or controlled by a company.
- **Scope 2:** Indirect emissions from purchased electricity, heating and cooling.
- **Scope 3:** Other indirect emissions across a company's supply chain and business activities.
- **CDN (Content Delivery Network):** A network of servers that delivers digital content to users efficiently and quickly.
