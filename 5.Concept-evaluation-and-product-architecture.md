<html>
<body>
<!--StartFragment--><!--try--><!--try-b--><!--comp--><!--comp--><!--comp--><html><head></head><body><div><!----><!----><!--if--><!--if--><!--if--><!----><!--if--><div><!--comp--><!--for--><!--it--><p><!--comp--><!--for--><!--it--><!--if-->Yes. For GitHub, save the following as <!--/if--><!--/it--><!--it--><strong><!--comp--><!--for--><!--it--><code><!--comp--><!--for--><!--it--><!--if-->README.md<!--/if--><!--/it--><!--/for--><!--/comp--></code><!--/it--><!--/for--><!--/comp--></strong><!--/it--><!--it--><!--if-->. It keeps your <!--/if--><!--/it--><!--it--><strong><!--comp--><!--for--><!--it--><!--if-->TEAM 04 Product Architecture<!--/if--><!--/it--><!--/for--><!--/comp--></strong><!--/it--><!--it--><!--if-->, Activity 2.1, Activity 2.2, and Activity 3 structure in Markdown tables.<!--/if--><!--/it--><!--/for--><!--/comp--></p><!--/it--><!--it--><p><!--comp--><!--for--><!--it--><!--if-->:::writing{variant="document" id="74136" title="TEAM 04 — Product Architecture"}<!--/if--><!--/it--><!--/for--><!--/comp--></p><!--/it--><!--it--><h1><!--comp--><!--for--><!--it--><!--if-->TEAM Number - 04<!--/if--><!--/it--><!--/for--><!--/comp--></h1><!--/it--><!--it--><h1><!--comp--><!--for--><!--it--><!--if-->Product Architecture<!--/if--><!--/it--><!--/for--><!--/comp--></h1><!--/it--><!--it--><hr><!--/it--><!--it--><h2><!--comp--><!--for--><!--it--><!--if-->Activity 2 — Functional Clustering &amp; Subsystem List<!--/if--><!--/it--><!--/for--><!--/comp--></h2><!--/it--><!--it--><p><!--comp--><!--for--><!--it--><strong><!--comp--><!--for--><!--it--><!--if-->Activity 2.1 — Functional Clustering:<!--/if--><!--/it--><!--/for--><!--/comp--></strong><!--/it--><!--it--><!--if--> 20 mins<!--/if--><!--/it--><!--it--><!--if-->
<!--/if--><!--/it--><!--it--><strong><!--comp--><!--for--><!--it--><!--if-->Activity 2.2 — Subsystem List:<!--/if--><!--/it--><!--/for--><!--/comp--></strong><!--/it--><!--it--><!--if--> 20 mins<!--/if--><!--/it--><!--it--><!--if-->
<!--/if--><!--/it--><!--it--><strong><!--comp--><!--for--><!--it--><!--if-->Activity 3 — Interaction Details:<!--/if--><!--/it--><!--/for--><!--/comp--></strong><!--/it--><!--it--><!--if--> 15 mins<!--/if--><!--/it--><!--/for--><!--/comp--></p><!--/it--><!--it--><hr><!--/it--><!--it--><h2><!--comp--><!--for--><!--it--><!--if-->Activity 2.1 — Functional Clustering<!--/if--><!--/it--><!--/for--><!--/comp--></h2><!--/it--><!--it--><div>
Sl. No. | Functional Cluster
-- | --
1 | Indication
2 | Movement
3 | Mechanisms

</div><!--/it--><!--it--><hr><!--/it--><!--it--><h1><!--comp--><!--for--><!--it--><!--if-->Final Product Architecture<!--/if--><!--/it--><!--/for--><!--/comp--></h1><!--/it--><!--it--><!--if--><!--if--><!--if--><!--if--><!--if--><!--if--><!--switch--><!--comp--><pre><!--comp--><!--for--><!--it--><code><!--comp--><!--for--><!--it--><!--if-->                         ┌──────────────────────┐
                         │      TEAM 04         │
                         │  PRODUCT ARCHITECTURE│
                         └──────────┬───────────┘
                                    │
             ┌──────────────────────┼──────────────────────┐
             │                      │                      │
             ▼                      ▼                      ▼
      ┌──────────────┐       ┌──────────────┐       ┌──────────────┐
      │  INDICATION  │◄─────►│   MOVEMENT   │◄─────►│  MECHANISMS  │
      └──────────────┘       └──────────────┘       └──────────────┘
             ▲                      ▲                      ▲
             │                      │                      │
             └──────────────────────┴──────────────────────┘
                         System Integration

       ─────────────────────────────────────────────────────
                         INTERACTIONS
       ─────────────────────────────────────────────────────

       SPATIAL
       • Mounting interfaces
       • Physical alignment
       • Chassis/frame connection

       DATA
       • Drive commands
       • Position feedback
       • Status signals
       • Face tracking information

       MATERIAL
       • Load/mechanism interaction
       • Physical handling
       • No direct material transfer with indication
<!--/if--><!--/it--><!--/for--><!--/comp--></code><!--/it--><!--/for--><!--/comp--></pre><!--/comp--><!--/switch--><!--/if--><!--/if--><!--/if--><!--/if--><!--/if--><!--/if--><!--/it--><!--it--><hr><!--/it--><!--it--><h1><!--comp--><!--for--><!--it--><!--if-->Conclusion<!--/if--><!--/it--><!--/for--><!--/comp--></h1><!--/it--><!--it--><p><!--comp--><!--for--><!--it--><!--if-->The product architecture for <!--/if--><!--/it--><!--it--><strong><!--comp--><!--for--><!--it--><!--if-->Team 04<!--/if--><!--/it--><!--/for--><!--/comp--></strong><!--/it--><!--it--><!--if--> is divided into three main subsystems:<!--/if--><!--/it--><!--/for--><!--/comp--></p><!--/it--><!--it--><ol start="1"><!--comp--><!--for--><!--it--><li><!--comp--><!--for--><!--it--><strong><!--comp--><!--for--><!--it--><!--if-->Indication<!--/if--><!--/it--><!--/for--><!--/comp--></strong><!--/it--><!--it--><!--if--> — provides user alerts, feedback, and status information.<!--/if--><!--/it--><!--/for--><!--/comp--></li><!--/it--><!--it--><li><!--comp--><!--for--><!--it--><strong><!--comp--><!--for--><!--it--><!--if-->Movement<!--/if--><!--/it--><!--/for--><!--/comp--></strong><!--/it--><!--it--><!--if--> — controls positioning, orientation, and movement of the system.<!--/if--><!--/it--><!--/for--><!--/comp--></li><!--/it--><!--it--><li><!--comp--><!--for--><!--it--><strong><!--comp--><!--for--><!--it--><!--if-->Mechanisms<!--/if--><!--/it--><!--/for--><!--/comp--></strong><!--/it--><!--it--><!--if--> — performs the required mechanical operations and load handling.<!--/if--><!--/it--><!--/for--><!--/comp--></li><!--/it--><!--/for--><!--/comp--></ol><!--/it--><!--it--><p><!--comp--><!--for--><!--it--><!--if-->The subsystems interact through <!--/if--><!--/it--><!--it--><strong><!--comp--><!--for--><!--it--><!--if-->spatial, data, and material interfaces<!--/if--><!--/it--><!--/for--><!--/comp--></strong><!--/it--><!--it--><!--if-->. These interactions define how the different parts of the product communicate, connect, and operate together as a complete system.<!--/if--><!--/it--><!--/for--><!--/comp--></p><!--/it--><!--it--><hr><!--/it--><!--it--><h3><!--comp--><!--for--><!--it--><!--if-->TEAM 04<!--/if--><!--/it--><!--/for--><!--/comp--></h3><!--/it--><!--it--><p><!--comp--><!--for--><!--it--><strong><!--comp--><!--for--><!--it--><!--if-->Product Architecture<!--/if--><!--/it--><!--/for--><!--/comp--></strong><!--/it--><!--it--><!--if-->
<!--/if--><!--/it--><!--it--><strong><!--comp--><!--for--><!--it--><!--if-->Activity 2.1:<!--/if--><!--/it--><!--/for--><!--/comp--></strong><!--/it--><!--it--><!--if--> Functional Clustering<!--/if--><!--/it--><!--it--><!--if-->
<!--/if--><!--/it--><!--it--><strong><!--comp--><!--for--><!--it--><!--if-->Activity 2.2:<!--/if--><!--/it--><!--/for--><!--/comp--></strong><!--/it--><!--it--><!--if--> Subsystem List<!--/if--><!--/it--><!--it--><!--if-->
<!--/if--><!--/it--><!--it--><strong><!--comp--><!--for--><!--it--><!--if-->Activity 3:<!--/if--><!--/it--><!--/for--><!--/comp--></strong><!--/it--><!--it--><!--if--> Interaction Details :::<!--/if--><!--/it--><!--/for--><!--/comp--></p><!--/it--><!--/for--><!--/comp--></div><!--comp--><!--/comp--><!----><!--/if--><!----><!--/if--><!--/if--><!--/if--><!----><!----><!--for--><!--/for--></div><!----><!--/comp--><!--/comp--><!--/comp--><!--/try-b--><!--/try--><!----></body></html><!--EndFragment-->
</body>
</html>