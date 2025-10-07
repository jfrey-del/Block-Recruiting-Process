# Block-Recruiting-Process
```mermaid
flowchart TD
    subgraph Phase1["Phase 1: Prep & Align"]
        A1[Assigned Req] --> A2[Job Description & Interview Setup]
        A2 --> A3[Recruiter Kickoff & Strategy Meeting]
        A1 -.->|Prerequisites| C1[Hiring Manager Readiness Checklist]
        A2 -.->|Tools| C2[Standardized JD Templates]
        A3 -.->|Output| C3[Detailed Recruiting Plan]
    end

    subgraph Phase2["Phase 2: Attract & Engage"]
        B1[Sourcing via GEM] --> B2[Recruiter Phone Screen]
        B2 --> B3[Pipeline Management]
        B1 -.->|SLA| D1[Proactive Talent Discovery]
        B2 -.->|Duration| D2[30min L3+/15min L1-L2]
        B3 -.->|Commitment| D3[24hr Feedback/1wk Updates]
    end

    subgraph Phase3["Phase 3: Assess & Validate"]
        E1[Discovery Interview] --> E2[Assessment]
        E2 --> E3[Team Interviews]
        E3 --> E4[Optional: Finalist Round]
        E1 -.->|Type| F1[Skills-based Deep Dive]
        E2 -.->|Scope| F2[2hrs max, 2-day completion]
        E3 -.->|Format| F3[Max 4 interviews, 60min each]
        E4 -.->|For| F4[Senior/Specialized Roles]
    end

    subgraph Phase4["Phase 4: Decide, Close & Transition"]
        G1[Hiring Decision] --> G2[Offer]
        G2 --> G3[Post Hire]
        G1 -.->|Required| H1[Structured Debrief]
        G2 -.->|Process| H2[Streamlined with Clear Ownership]
        G3 -.->|Focus| H3[Smooth Transition & Feedback]
    end

    Phase1 --> Phase2
    Phase2 --> Phase3
    Phase3 --> Phase4

    style Phase1 fill:#e6f3ff,stroke:#4a90e2
    style Phase2 fill:#fff3e6,stroke:#f5a623
    style Phase3 fill:#e8f5e9,stroke:#7cb342
    style Phase4 fill:#fce4ec,stroke:#e91e63

    classDef milestone fill:#f8f9fa,stroke:#343a40,stroke-width:2px
    class A1,B1,E1,G1 milestone
