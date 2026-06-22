Python/Jupyter: Interactive Map of Domestic vs International Students at the Top 10 Universities in Ontario University
Link to data: https://data.ontario.ca/dataset/university-enrolment

[View Interactive Map](Assignment_3_Top_10_Ontario_Universities_Enrollment.html)

![Python Interactive Map](<Assignment3 Python Interactive Map Visualization.png>)

![Python Visualization](<Assignment3 Python Visualization.png>)

What software did you use?
Python in a Jupyter Notebook, using pandas for data processing, matplotlib to generate embedded bar charts, and folium to build the interactive HTML map.

Who is your intended audience?
Prospective students and the general public who want to understand where Ontario's largest universities are located and how each institution compares in terms of domestic and international enrolment.

What information or message are you trying to convey?
That Ontario's top 10 universities vary significantly in size and international student composition. Hovering over each university reveals a bar chart breaking down exactly how many domestic and international students attend, allowing viewers to compare institutions at a glance without leaving the map.

What aspects of design did you consider?
Circle size is scaled to total enrolment so viewers can immediately compare institutions visually. Blue and orange are used consistently across the map and the embedded bar charts — blue for domestic, orange for international. The bar chart adds a second layer of detail on demand without cluttering the map. A size legend in the bottom right explains what circle sizes represent. The light neutral map background keeps focus on the university markers rather than geographic detail.

How did you ensure reproducibility?
The entire visualization is produced by a single Jupyter Notebook. Anyone with the source Excel file and the pandas, matplotlib, and folium libraries installed can run the notebook and reproduce the exact map. No manual steps are required between loading the data and generating the output.

How did you ensure accessibility?
The hover tooltip provides all key figures as text — school name, domestic count, international count, total, and international share percentage, so the visualization is not dependent on interpreting circle sizes visually. Blue and orange have strong contrast against each other. The legend explicitly defines what each circle size represents so no prior knowledge is needed to read the map.

Who might be impacted?
Prospective students choosing between institutions, particularly international students assessing where they would feel most represented based on international enrolment share. Domestic students and Ontario taxpayers may also be interested given ongoing federal policy debates around international student caps, which caused a visible drop in international enrolment in 2024-25.

How did you choose which features to include or exclude?
Only the top 10 universities by total enrolment were included to keep the map focused and legible — displaying all 23 institutions would crowd southern Ontario where most universities cluster. Only the 2024-25 fiscal year was used to show the current state rather than historical trends. Graduate and undergraduate enrolment were combined to give a complete institutional headcount.

What underwater labour contributed to this?
Coordinates for all 10 universities had to be manually looked up and added to the code since the dataset contains no geographic information. Each bar chart is generated as a matplotlib figure, converted to a PNG image, and embedded directly into the map. The HEADCOUNT column contained suppressed values marked as asterisks that needed to be converted to numeric before aggregation could proceed.