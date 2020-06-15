<a id="top"></a>
![logo](https://user-images.githubusercontent.com/9198668/78933114-51fa3500-7adb-11ea-9c2f-d55f12e090f4.png)
***


# Table of Contents
1. [Introduction](#Introduction)
2. [Background perspective](#Background-perspective)
3. [Intended audience](#Intended-audience)
4. [What next?](#What-next)

***

[DOCUMENT IN PROGRESS - THANK YOU FOR YOUR PATIENCE]


<a href="#top">Back to top</a>



<img width="1135" alt="Group 191(1)" src="https://user-images.githubusercontent.com/9198668/84612682-f2157580-aef3-11ea-83b3-b02686f95c5c.png">




Background perspective


NPIs
	Which NPIs are collected?

	Selection Criteria

	How do we define a Lockdown?


The platform
	Editors' Interface
	

Known limitations
	Territories
	Territory-wide information
		(see roadmap)

Methodology
	Collecting Sources (Where do we get our sources?)
		Public Submissions
	
	Data Point codification

Transpareny & Accountability
Everyone has access to the Data Points



Disputes and Deliberations
	How to file a Dispute?
        Deliberation platform

















# Methodology

## How do we define a Lockdown?
Unfortunately there is no scale, to our knowledge, to measure lockdowns.  
We therefore evaluate the situation from the perspective of the respect of the Human Right Article XXX
For more information on how we quantify Lockdowns, see XXXX (Editor's Guideline)




# Known limitations
We need to keep the information at Territory wide.
Future feature on Roadmap. Visit Roadmap.


# Background perspective
Based on UDHR.
Each data point is measuring infringements of Universal Rights, International Rights, etc.


# Collection of Sources
Territory Policy
Sources Policy

## Where do we get our sources?
- Editors
- Anonymous submissions


# Data codification methodology

# Deliberations


Data in Project Lockdown revolves around Data Entry sets. 
Each Data Entry set is composed of a number of Data Points (which in turn are composed by attributes).

Every Data Entry is publicly available for transparency. When a user wishes to raise a concern, it can do so by filing a Deliberation request via GitHub.
LINK

For Editors, they can create Deliberations directly from the Data Source document.
Each Data Entry set has an IssueID and a Deliberation link field.

IssueID field: stores the Issue ID of the Deliberation (if existing)
- If empty = There is still no Issue opened for this Data Entry.
- If value (numeric) = Issue ID on GitHub.

The Deliberation link: field offers a hyperlink
- If IssueID is empty = Hyperlink to create a new Issue on GitHub of type Deliberation.
- If IssueId has a value (numeric) = Hyperlink to visit the Issue on GitHub.
 
Deliberations are created:
Title: Including the Data Entry UUID for easy search.
Body: Some simple introduction text.

