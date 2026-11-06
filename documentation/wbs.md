```mermaid
graph LR
    Root[Smart Parking Platform]

    %% Level 2 Teams
    Root --> B[1.1 Backend/API]
    Root --> P[1.2 Payment Integration]
    Root --> M[1.3 Mapping & Location]
    Root --> W[1.4 Web Application]
    Root --> Mo[1.5 Mobile App]
    Root --> QA[1.6 QA & Testing]

    %% Level 3 Backend
    B --> B1[1.1.1 Setup User registration<br>and authentication]
    B --> B2[1.1.2 Integrate the License<br>Plate Reader software]
    B --> B3[1.1.3 Build architecture for<br>3rd party bookings]
    B --> B4[1.1.4 Configure dynamic<br>pricing engine]
    B --> B5[1.1.5 Milestone:<br>Backend Infrastructure Deployed]

    %% Level 3 Payment
    P --> P1[1.2.1 Integrate digital payment<br>processing APIs]
    P --> P2[1.2.2 Start database to<br>record receipts]
    P --> P3[1.2.3 Milestone:<br>Payment Gateway Live]

    %% Level 3 Mapping
    M --> M1[1.3.1 Build interactive map to<br>see live parking availability]
    M --> M2[1.3.2 Integrate handoff to<br>external default navigation]
    M --> M3[1.3.3 Milestone:<br>Location Services Connected]

    %% Level 3 Web App
    W --> W1[1.4.1 Build operator admin<br>dashboard UI]
    W --> W2[1.4.2 Create views that support<br>live occupancy reporting]
    W --> W3[1.4.3 Milestone:<br>Web Portal Live]

    %% Level 3 Mobile App
    Mo --> Mo1[1.5.1 Build driver profiles]
    Mo --> Mo2[1.5.2 Create advanced<br>reservation/cancellation logic]
    Mo --> Mo3[1.5.3 Build UI for<br>current activity]
    Mo --> Mo4[1.5.4 Sync push notifications<br>for sessions]
    Mo --> Mo5[1.5.5 Milestone:<br>Mobile App Ready for UAT]

    %% Level 3 QA
    QA --> QA1[1.6.1 All parts of app are<br>compliant with city laws]
    QA --> QA2[1.6.2 Test app end-to-end]
    QA --> QA3[[1.6.3 Goal:<br>Project Can Be Deployed]]

    %% Styling
    classDef default fill:#f9f9f9,stroke:#333,stroke-width:1px;
    classDef root fill:white,stroke:#003d59,stroke-width:2px,color:black;
    classDef milestone fill:#d4edda,stroke:#28a745,stroke-width:2px;
    
    class Root root;
    class B5,P3,M3,W3,Mo5,QA3 milestone;