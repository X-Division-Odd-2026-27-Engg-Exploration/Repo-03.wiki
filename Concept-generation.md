# 4.1 Establishing functions
No.| User Function | Designer Function |
---|---------------|-------------------|
1 | Easy to use. | Design a simple and user-friendly mechanism.|
2 | Clean the bottle quickly. | Provide an efficient cleaning mechanism.|
3 | Remove the dirt and stains. | Select high-pressure nozzles and suitable detergent.  |
4 | Clean the inside of the bottle.| Design a brush and scrubbing components.|
5 | Use less water.| Optimize water flow and minimize waste.|
6 | Require less physical effort.| Automate the bottle loading, spraying, and unloading.|
7 | Safety controls.| Emergency stop button in case of negligence. |
 8 | maintenance.| Provide motorized or easy to operate components.|
9 | Shape accommodation.| Flexible loading mechanism to fit different shapes and sizes.|

# 4.2 Function tree
```mermaid
flowchart LR
    %% Custom Styling to match the clean rectangular look
    classDef default fill:#fff,stroke:#000,stroke-width:1px,color:#000;
    
    %% Root Node
    Root["Clean the<br>bottle"]
    
    %% Level 1 Nodes
    L1_1["Hold and rotate bottle"]
    L1_2["Clean bottle"]
    L1_3["Handle water"]
    L1_4["Control process"]
    
    %% Level 2 Nodes (Sub-functions)
    L2_1_1["Hold bottle"]
    L2_1_2["Clamp bottle"]
    L2_1_3["Rotate bottle 360°"]
    
    L2_2_1["Spray washing liquid"]
    L2_2_2["Scrub inner surface"]
    L2_2_3["Rinse bottle"]
    
    L2_3_1["Store clean / washing water"]
    L2_3_2["Pump water into bottle"]
    L2_3_3["Remove dirty water"]
    L2_3_4["Collect waste water"]
    
    L2_4_1["Detect bottle"]
    L2_4_2["Control sequence / timing"]
    L2_4_3["Indicate machine status"]
    L2_4_4["Start / stop operation"]

    %% Connections
    Root --> L1_1
    Root --> L1_2
    Root --> L1_3
    Root --> L1_4
    
    L1_1 --> L2_1_1
    L1_1 --> L2_1_2
    L1_1 --> L2_1_3
    
    L1_2 --> L2_2_1
    L1_2 --> L2_2_2
    L1_2 --> L2_2_3
    
    L1_3 --> L2_3_1
    L1_3 --> L2_3_2
    L1_3 --> L2_3_3
    L1_3 --> L2_3_4
    
    L1_4 --> L2_4_1
    L1_4 --> L2_4_2
    L1_4 --> L2_4_3
    L1_4 --> L2_4_4
```

#4.3 Morphological chart