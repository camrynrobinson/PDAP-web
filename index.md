---
title: "Communicating Findings"
---

# {{ site.title }}

*A one-page research summary. See [Paradata](paradata.md) for methodological choices/issues/implications, [Practice Exercises](exercises.md) for skill-building logs, and [Explore](explore.md) for 3d models.*

<section id="question" class="section-block" markdown="1">

## 1. Research Question

Printing technology is fascinating and we take it for granted. I want to communicate how cool printing presses are - specifically the Chandler and Price press in the Book Arts Lab - to a broader audience than it is presently available to. Because the press is massive and heavy, it's only accessible if you can go into the B.A.L. If I can make a 3d model, then people can look at it from anywhere. How does this goal affect my interactions with the press?

</section>

<section id="strategy" class="section-block" markdown="1">

## 2. Data Collection Strategy & Tool

### Model 

I went through a number of strategies before finally settling on an approach that worked: See [Paradata](paradata.md) and [Exercises](exercises.md) for more on the progression. 

Ultimately what ended up working the best was:
1. Using [PolyCam](https://poly.cam/) and [RealityScan](https://www.realityscan.com/) on my iPhone to scan the press
2. Exporting those captures from my phone to my computer as .glb files
3. Using [OptimizeGLB](https://optimizeglb.com/) to reduce the file sizes 
4. Using Dr. Graham's template to create a GitHub Pages website 
5. Using Dr. Graham's code snippets to add model viewers
6. Uploading reduced files to the website


### Press

To learn about the press itself, I reached out to Senior Archivist Patti Harper and Master Printer Larry Thompson from the Book Arts Lab; they very graciously shared with me access to the press for scanning and a collection of information about the press's history which they had collected throughout their time at Carleton. This project would have been impossible without them and I am incredibly grateful for their patience and cooperation. 

</section>

<section id="data" class="section-block" markdown="1">

## 3. Data Collection & Transformation

Describe the raw data collected ([`data/raw/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/data/raw)) and how your transformation workflow ([`scripts/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/scripts)) produced [`_data/findings_summary.csv`]({{ site.github.repository_url }}/blob/{{ site.github.source.branch | default: 'main' }}/_data/findings_summary.csv).

</section>

<section id="findings" class="section-block" markdown="1">

## 4. Findings

Communicate your findings in this section. 

<!-- You might also wish to create a table summarizing your findings; the table below is generated automatically from `_data/findings_summary.csv` which you can modify as appropriate. If you don't want the table, delete its html from `index.md`:

--> 

<!-- <table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Count</th>
      <th>Key Observation</th>
    </tr>
  </thead>
  <tbody>
    {% for row in site.data.findings_summary %}
    <tr>
      <td>{{ row.category }}</td>
      <td>{{ row.count }}</td>
      <td>{{ row.observation }}</td>
    </tr>
    {% endfor %}
  </tbody>
</table>

-->

<!-- To add a chart uploaded to assets/images/, uncomment and update the filename:
![Chart description]({{ '/assets/images/my-chart.png' | relative_url }})

-->

</section>

<!-- To add a 3d model on any of the .md pages, copy and paste this line (uncommented of course) where you want it:

{% include model-viewer.html
   file="your_model_file.glb"
   alt="3D scan of a human thoracic vertebra (T5 or T6)"
   caption="Figure 1: Interactive 3D mesh of human thoracic vertebra T5/T6 (drag to rotate, scroll to zoom)." %}

-->
