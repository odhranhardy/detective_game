```mermaid
flowchart TD
    A[Case Opens: Riley Chen Missing<br/>Last seen: Moonbeam Café post<br/>3 days ago] --> B{Choose Investigation Route}
    
    B --> C[Visit Moonbeam Café<br/>Talk to Staff]
    B --> D[Analyze Social Media<br/>Check Recent Posts]
    B --> E[Contact Riley's Sibling<br/>Alex Chen]
    
    C --> C1{Rhetoric Roll: Interview Sam the Barista}
    C1 -->|Success| C2[Learn: Riley never came in that day<br/>Security camera was broken<br/>Clue: Riley seemed stressed last week]
    C1 -->|Failure| C3[Sam is busy, gives minimal info<br/>Only confirms Riley wasn't there]
    
    D --> D1{Observation Roll: Social Media Analysis}
    D1 -->|Success| D2[Notice: Posting times changed recently<br/>@CoffeeCritic47 flagged location error<br/>Last 3 posts seem 'off-brand']
    D1 -->|Failure| D3[See obvious stuff: no posts for 3 days<br/>Last post was at Moonbeam Café]
    
    E --> E1{Choose Approach with Alex}
    E1 --> E2[Be Direct: Ask about Riley's wellbeing]
    E1 --> E3[Be Gentle: Express concern as fan]
    
    E2 --> E4{Rhetoric Roll: Gain Alex's Trust}
    E4 -->|Success| E5[Alex reveals: Riley was stressed about money<br/>Sponsorship deal fell through<br/>Been working with new 'manager']
    E4 -->|Failure| E6[Alex is defensive, gives little info<br/>Just says Riley is 'taking a break']
    
    E3 --> E7[Alex appreciates concern<br/>Shares that Riley seemed overwhelmed<br/>Mentions new business partner]
    
    C2 --> F{Second Round Investigation}
    C3 --> F
    D2 --> F
    D3 --> F
    E5 --> F
    E6 --> F
    E7 --> F
    
    F --> G[Investigate the New Manager<br/>Marcus Webb]
    F --> H[Check Riley's Apartment<br/>With Alex's Help]
    F --> I[Contact Fellow Influencer<br/>Taylor @TaylorMadeContent]
    
    G --> G1{Observation Roll: Research Marcus Webb}
    G1 -->|Success| G2[Discover: Webb has questionable history<br/>Other influencers cut ties with him<br/>Promises big deals that don't materialize]
    G1 -->|Failure| G3[Find basic info: New talent manager<br/>Recent LinkedIn profile]
    
    H --> H1{Observation Roll: Search Apartment}
    H1 -->|Success| H2[Find: Packed suitcase hidden in closet<br/>Plane ticket to Portland dated 4 days ago<br/>Note: 'Need to disappear for a while']
    H1 -->|Failure| H3[Apartment looks normal<br/>Some clothes missing<br/>Phone charger gone]
    
    I --> I1{Rhetoric Roll: Get Taylor to Open Up}
    I1 -->|Success| I2[Taylor reveals: Riley was scared of Marcus<br/>He was demanding content that made Riley uncomfortable<br/>Riley mentioned 'going off-grid']
    I1 -->|Failure| I3[Taylor is cautious<br/>Confirms Riley seemed stressed lately<br/>Mentions business troubles]
    
    G2 --> J{Final Deduction Phase}
    G3 --> J
    H2 --> J
    H3 --> J
    I2 --> J
    I3 --> J
    
    J --> K{Choose Your Conclusion}
    K --> L[Riley fled to escape Marcus<br/>Voluntary disappearance for safety]
    K --> M[Riley staged disappearance<br/>For publicity/content]
    K --> N[Marcus manipulated/coerced Riley<br/>Potentially dangerous situation]
    
    L --> L1[Contact Alex with findings<br/>Suggest reaching out to Riley privately<br/>Case closed: Self-preservation]
    
    M --> M1[Predict Riley will return<br/>With comeback content<br/>Case closed: Publicity stunt]
    
    N --> N1[Recommend contacting authorities<br/>Provide evidence about Marcus<br/>Case closed: Intervention needed]
    
    style A fill:#e1f5fe
    style J fill:#f3e5f5
    style L1 fill:#e8f5e8
    style M1 fill:#fff3e0
    style N1 fill:#ffebee
```