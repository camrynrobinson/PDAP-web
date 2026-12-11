---
title: "Communicating Findings"
---

# {{ site.title }}

*A one-page research summary. See [Paradata](paradata.md) for methodological choices/issues/implications, [Practice Exercises](exercises.md) for skill-building logs, and [Explore](explore.md) for 3d models.*

<section id="question" class="section-block" markdown="1">

## 1. Research Question

Printing technology is fascinating and we take it for granted. I want to communicate how cool printing presses are - specifically the Chandler and Price press in the Book Arts Lab - to a broader audience than it is presently available to. Because the press is massive and heavy, it’s only accessible if you can go into the B.A.L. If I can make a 3d model, then people can look at it from anywhere. How does this goal affect my interactions with the press?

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

After much trial and error in hopes of capturing as much detail as possible in my finished model, I used PolyCam and RealityScan's built-in auto-capture software to scan the machine and construct the models, then used OptimizeGLB to reduce the sizes of my files to a size I could upload to GitHub. Then I used Dr. Graham's term project template, which included html for a 3D model viewer, to create a Github Pages site and host the models on. 

</section>

<section id="findings" class="section-block" markdown="1">

## 4. Findings

I found that I was unable to capture as much detail as I would have liked because I am unfamiliar with 3D modelling tools. The process of attempting to create a 3D model required a much more thorough and detailed inspection of the press than simply photographing it would have, but also required a lot more work on the model component than on the machine itself which created a feeling of distance and separation from the object which was intended to be the focus of the project. 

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
