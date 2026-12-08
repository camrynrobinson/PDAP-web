---
title: "Paradata & Methodological Reflection"
permalink: /paradata/
---

# Paradata: Choices, Issues, and Implications

This document records the decisions, obstacles, and consequences across every stage of the project.

---

## 1. Defining the Question
* **Choices made:** (How and why you narrowed or reframed your initial idea.) When I started by thinking about what kind of archaeological sites were available to investigate on campus, I was immediately overwhelmed by choices. There were so many opportunities to pursue I didn't even know where to begin. Around this time I had just written a paper for another class which had led me down a veritable rabbit hole about printing presses, so they were on my mind and I was eager for an opportunity to discuss them further. I'm studying history in hopes of eventually becoming a book and paper conservator, so I have been pestering Larry Thompson at the Carleton Book Arts Lab since before I was even officially enrolled as a Carleton student in hopes of spending time in there, and he suggested my best course of action was to find a project which required lab access and he would be happy to oblige. After our Billings Estate field trip, Dr. Graham suggested photogrammetry as a 
* **Issues encountered:** (Ambiguities, scope creep, or conceptual challenges.) When we first learned about this project I was absolutely dreading the seemingly incomprehensible amount of data that would be required to pursue any of the ideas I was coming up with. I was really focused on making something 'useful', and to me that meant something big, that encompassed multiple objects or locations. I was focused on transforming the data by comparison - like the activity we did in Week 6 with the Archaeostats data, generating graphs in a Colab Notebook to see if any patterns emerged from different combinations of variables. Initially my plan was to take a scan of the whole lab 
* **Implications:** (What your framing leaves *out*, and how it shapes what can be claimed.)

## 2. Designing & Building the Collection Strategy / Tool
* **Choices made:** (Why this tool/instrument/platform instead of alternatives.) The plan I ultimately ended up following was to scan the machine using PolyCam and RealityScan, export the scans from my phone to my laptop as .glb files, reducing the size of those files using OptimizeGLB
* **Issues encountered:** (Rate limits, UI changes, schema mismatches, ethical/privacy constraints.) RealityScan does have an AR mode to guide the user and help ensure there is enough overlap between each frame to create a point, but using it requires significantly more processing and causes the app to crash even more frequently than it does with the standard capture modes. 
* **Implications:** (What biases or blind spots the tool introduces into the dataset.) I don't know exactly how PolyCam is assembling the models for me or how it is interpreting my photos so it's hard to correct for errors: for example, each of the reconstructions struggled to capture thinner, extended parts of the machine (like the free wheel, the foot pedal, or the keys on the ink dispenser for example) in a slightly different way. Because I wasn't sure how the models were being constructed and neither PolyCam nor RealityScan have integrated sculpting tools, I couldn't fix those dents/holes relative to the photos. Similarly, I don't know what OptimizeGLB does to reduce my model file sizes so effectively, creating another unknown variable in my process. I tried to do it myself by reducing the size of the texture image file and simplifying the mesh in Blender, but my results were inconsistent in both reduction size and quality, so I decided to outsource the task instead. According to OptimizeGLB's FAQ and privacy policy they state everything happens locally in the user's browser, no model information is uploaded to or saved by OptimizeGLB, Google, etc. unless a user specifically reaches out for support, everything is open source, free, and requires no sign-up. This sounds great, but I am nonetheless limited by a rudimentary understanding of programming and computers which prevents me from investigating further on my own and requires me to trust that the developers of these programs are acting in good faith. 

## 3. Collecting & Transforming the Data
* **Choices made:** (Cleaning rules: missing values, deduplication, categorization, encodings).
* **Issues encountered:** (Malformed records, edge cases, lost precision during transformation) PolyCam only allows 150 frames/scan and 10 reconstructions per non-paying user. RealityScan allows 300 frames/scan and unlimited reconstructions, but the app has been notoriously unreliable and frequently crashes mid-scan or fails mid-reconstruction process. 
* **Implications:** (How transformation decisions alter counts, distributions, or interpretation.)

## 4. Communicating Findings on a One-Page Website
* **Choices made:** (Visual hierarchy, what was included vs. omitted for clarity, accessibility choices.)
* **Issues encountered:** (Layout, Jekyll/Markdown rendering, or GitHub Pages deployment challenges.)
* **Implications:** (How presentation choices steer reader takeaways, and potential oversimplifications).
