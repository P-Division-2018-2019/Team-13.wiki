### **Below are identified and prioritised objectives**

1. Safety
2. Cost effective
3. Multiple shapes
4. Portability

***

### **Assign Weightage for the stated Objectives**

|                 **Objectives** |                   **Weightage** |
| --- | --- |
|                    Safety |                       9 |
|                  Cost effective |                       7 |
|                   Multiple shapes   |                       6 |
|                    Portability |                        5 |


***

### **PUGH CHART**

| **Objectives** | **Weightage** | **Design idea** **1**| **Design idea** **2** | **Design idea** **3**| **Design idea** **4** |
| --- | --- | --- | --- | --- | --- |
|  Safety |                9 |          0  |        Datum |           -  |           0 |
|  Cost effective |                 7 |          ++ |        Datum |           -- |           + |
|  Multiple shapes |                 6 |          ++ |        Datum |          0 |          + |
|  Portability |                 5 |          + |        Datum |          - |           + |
|   **+score** |   |           31         |           0 |           0 |          18 |
|   **-score** |   |           0  |           0 |           -28 |           0 |
|   **Total** |   |               31 |           0 |           -28 |          18 |

#### The best concept selected is **Design idea 1 .**



***









### **Justification**

| **Design idea no.** | **Objective** | **Score given** | **justification** |
| --- | --- | --- | --- |
|  1 | Safety | 0 | Both the design are safe enough to use. Both are equally safe.|
|  | Cost effective | ++ | Button are much cheaper than screen displays. Also feeding and bending mechanism is not so costly |
|  | Multiple shapes | ++ | Copper tube with stepper motor mechanism is capable of making even 3D shapes with some modifications. The same thing cannot happen with rotating disk mechanism |
|  | portability | + | Components used are much lighter in weight makes it easy to move from place to place. |
|  2 |            Safety | Datum | ----- |
| | Cost effective | Datum |               ----- |
| | Multiple shapes | Datum |               ----- |
| | Portability | Datum |               ----- |
|  3 |            Safety | - | The storage used is not that safe as the wire is hanging loose and get tangled. |
| | Cost effective | -- | The pneumatic cylinder is much more costly than the rotating disk. Speech recognition may need a small computer or mobile. |
| | Multiple shapes | 0 | Even concept 3 is as good as 2 for the purpose of bending wire. |
| | Portability | - | The feeding mechanism is delicate and the pneumatic cylinder is much heavier making it harder for transportation. |
|  4 |            Safety | 0 | This concept is safe enough to work on. |
| | Cost effective | + | The conveyor belt uses 2 motors which is less costly than the piston. Also remote is also cheaper than display. |
|  | Multiple shapes | + | It can also make the same shapes as of concept 2 but much more faster and easily. |
|  | Portability | + | The parts used are much lighter and can be moved easily. |


***

### **Identified Sub System:**

| **Identified Sub Systems list        Sl.No** | **Sub System name** |
| --- | --- |
| 1 | Storage unit |
| 2 | Feeding and straightening unit |
| 3 | Input(processing) unit |
| 4 | Bending unit |

### **Identified Subsystems**
- Storage 
- Feeding and Straighten
- Input and Processing
- Bending


***

### **Clustering of Sub-functions**

![](https://user-images.githubusercontent.com/46955956/53156656-df33af00-35e5-11e9-803b-b5523870c4f2.jpg)

***


**Component Hierarchy**
![](https://user-images.githubusercontent.com/46955956/53151795-04222500-35da-11e9-8541-fc11e101ea5e.jpg)

***


### **Interaction Details:**

| Sub System 1  | Sub System 2 | Sub system 3 | Sub System 4 |
| --- | --- | --- | --- |
| Energy Interaction | Yes | No | No |
| Data Interaction | No | No | No |
| Material Interaction | Yes | No | Yes |
| Spatial Interaction | Yes | No | No |


**Explanation:** There is energy, material and spatial interaction between subsystem 1 and subsystem 2 and there is a material interaction between subsystem 1 and 4. The mechanical energy is required to pull the wire from the storage roller and the wires are passed into feeding rollers. Since the length of wire is limited the bending and storing unit must be closer. The same wire is passing from storage roller to copper tube.



| Sub System 2  | Sub System 1 | Sub system 3 | Sub System 4 |
| --- | --- | --- | --- |
| Energy Interaction | Yes | Yes | Yes |
| Data Interaction | No | Yes | No |
| Material Interaction | Yes | No | Yes |
| Spatial Interaction | Yes | No | No |


**Explanation:** material is passed into the feeder by mechanical energy. Within subsystem 2 and 3 there is a data (shape of the wire) flow through electrical energy. Within subsystem 2 and 4 wire as a material is passed to feeder by using mechanical energy.





| Sub System 3  | Sub System 1 | Sub system 2 | Sub System 4 |
| --- | --- | --- | --- |
| Energy Interaction | No | Yes | No |
| Data Interaction | No | Yes | yes |
| Material Interaction | No | No | No |
| Spatial Interaction | No | No | No |


**Explanation:** Within subsystem 2 and 3 there is a data (shape of the wire) flow through electrical energy. There is data interaction between subsystem 3 and 4. The data is flows through input into the bender to bend the wire in according shapes.



| Sub System 4  | Sub System 1 | Sub system 2 | Sub System 3 |
| --- | --- | --- | --- |
| Energy Interaction | No | Yes | No |
| Data Interaction | No | No | yes |
| Material Interaction | Yes | Yes | No |
| Spatial Interaction | No | No | No |


**Explanation:** there is a material interaction between subsystem 4 and 1. The wire is passed into bender through storage unit for bending. Within subsystem 2 and 4 wire as a material is passed to feeder by using mechanical energy. There is data interaction between subsystem 3 and 4. The data is flows through input into the bender to bend the wire in according shapes.
