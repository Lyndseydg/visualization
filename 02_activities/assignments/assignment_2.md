# Data Visualization

## Assignment 2: Good and Bad Data Visualization

### Requirements:

- Data visualizations are important tools for communication and convincing; we need to be able to evaluate the ways that data are presented in visual form to be critical consumers of information 
- To test your evaluation skills, locate two public data visualizations online, one good and one bad  
    - You can find data visualizations at https://public.tableau.com/app/discover or https://datavizproject.com/, or anywhere else you like! 
- For each visualization (good and bad):  
    - Explain (with reference to material covered up to date, along with readings and other scholarly sources, as needed) why you classified that visualization the way you did.
      ```
      Your answer..
      ```
    - How could this data visualization have been improved?  
      ```
      Your answer...

      ```
Visualizations are taken from: https://public.tableau.com/app/discover

Good Visualization: Global CO₂ Emission Dynamics Across Continents (1970–2024) by Viktoria Simon

Why It Is a Good Visualization
This visualization is an effective example of data communication. First, it uses an appropriate chart type for the data. Displaying emissions over time by continent calls for a time-series format, and this visualization uses one that allows viewers to track trends longitudinally consistent with the principle that chart type should match the nature of the data (temporal, comparative, and continuous). Edward Tufte's concept of "data-ink ratio" is relevant here: good visualizations maximize the amount of ink devoted to communicating actual data rather than decorative elements, and a clean time-series design achieves this well.
Second, the geographic scope is clearly communicated. Breaking data down by continent rather than individual countries reduces visual clutter. Additionally, it uses a clean temporal layout, allowing viewers to immediately see long term emission trends across continents. The color palette is perceptually distinct, avoiding overlap between categories an essential practice emphasized by Alberto Cairo. 
Third, the title is specific and informative ("Global CO₂ Emission Dynamics Across Continents, 1970–2024"), giving the viewer an immediate frame of reference, time range, subject, and unit of analysis before they interpret any data. This supports rapid comprehension and reduces cognitive load.

How Could It Be Improved?
While strong overall, the visualization could be enhanced by including per-capita emissions alongside raw totals, as raw totals can mislead viewers into overweighting the emissions of highly populated regions. Adding an interactive tooltip showing exact values at specific years would improve precision. A brief annotation at key inflection points (e.g., COVID-19 2020 drop) would help viewers interpret spikes and troughs without needing prior knowledge.

Bad Visualization: Formula 1 Constructors | Radial Bump Chart (2006–2025) by Vivien Lee

Why It Is a Bad Visualization
This visualization, while visually striking, falls short on several principles of effective data communication. The primary flaw is the use of a radial layout for ranking data. A radial bump chart is not acceptable for business visualizations and is better suited for presentation and data-art purposes. Rankings are inherently linear, they go from first to last and wrapping them around a circle distorts the spatial encoding. Viewers must mentally "unroll" the circle to understand relative positions, adding unnecessary cognitive burden. Cleveland and McGill's (1984) research on graphical perception demonstrates that position along a common scale is the most accurate visual encoding, while position along a curved path is significantly harder to decode.
Second, the chart encodes 10 different constructors across 20 years of ranking changes simultaneously. Each constructor is assigned a bright, saturated color, but the radial layout causes lines to overlap frequently, creating visual clutter. Without strong separation or interactive filtering, the viewer struggles to follow any single team’s trajectory. Effective visualizations limit the number of competing data series to what the human eye can realistically track.
The circular design also lacks a clear narrative hierarchy. The viewer does not know where to start reading the chart, at the top of the circle, the left, or the highlighted segment. Time is encoded clockwise, but this is not intuitive; Western readers expect left to right or top to bottom temporal flow. As a result, the chart demands unnecessary cognitive effort. 
Finally, the radial bump chart obscures the most important insight: which constructors consistently perform well. A standard bump chart or line chart would make dominance patterns (e.g., Red Bull, Mercedes) immediately visible. Here, the circular form prioritizes aesthetics over analytical clarity.

How Could It Be Improved?
Replacing the radial layout with a standard linear bump chart (horizontal time axis, vertical rank axis) would dramatically improve readability while preserving all the same information. Allowing users to highlight one constructor at a time via interactivity would reduce visual noise. Using the official team colors (which are widely recognized in F1) more consistently would also help viewers identify teams faster. A small legend with team logos rather than text alone would further assist recognition.


- Word count should not exceed (as a maximum) 500 words for each visualization (i.e. 
300 words for your good example and 500 for your bad example)

### Why am I doing this assignment?:

- This assignment ensures active participation in the course, and assesses the learning outcomes
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story

### Rubric:

| Component               | Scoring   | Requirement                                                 |
|-------------------------|-----------|-------------------------------------------------------------|
| Data viz classification and justification | Complete/Incomplete | - Data viz are clearly classified as good or bad<br />- At least three reasons for each classification are provided<br />- Reasoning is supported by course content or scholarly sources |
| Suggested improvements  | Complete/Incomplete | - At least two suggestions for improvement<br />- Suggestions are supported by course content or scholarly sources |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 -  2026-06-09`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (assignment_2.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
