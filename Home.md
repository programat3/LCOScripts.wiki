# Circular Heatmaps
## How was it made
[code explanation](CircularHeatmaps)
## Example
![heatmap result](https://github.com/programat3/LCOScripts/blob/main/img/Heatmap%20Mirror.png)
## Requirement
Each telescope has a mirror with different layers, illustrated below.
![layer explanation](https://github.com/programat3/LCOScripts/blob/main/img/layer%20Display.jpg)

This mirror has temperature sensors that determine if actions to cool or heat the layer are necessary. Each sensor is displayed in the picture below.
![mirror display](https://github.com/programat3/LCOScripts/blob/main/img/Mirror%20Display.jpg)

As the mirror has 3 layers, we need to display 3 graphs, and as we also need to display 'absolute' and 'relative' temperatures, 6 graphs are required.
The Absolute graph needs to display the raw temperatures, with controlled outliers. On the other hand, the Relative graph needs to display temperatures relative to the actual room temperature.
On the other hand we need to display the temperatures of the cell, that are given in relative, those we keep in relative display.
![cell display](https://github.com/programat3/LCOScripts/blob/main/img/Cell%20Display.jpg)

# Logs
## How was it made
[code explanation](Logs)
## Example
![logs graph](https://github.com/programat3/LCOScripts/blob/main/img/LOGS%20(1).png)
## Requirement
Each telescope is controlled by a computer that runs many commands at once, launches alarms and displays information on the different systems it controls. This display is not optimal since it does not color the warnings or errors, and it is displayed in a small portion of the screen. We decided to showcase all logs on one panel for each telescope. As well as filtering by word and by severity.

# Temperature Panel
![All the panels](https://github.com/programat3/LCOScripts/blob/main/img/Captura%20de%20pantalla%202024-02-29%20090946.png)