<a id="top"></a>
![logo](https://user-images.githubusercontent.com/9198668/85232285-68543380-b430-11ea-8353-1aafb79baf78.png)
***


# Table of Contents
1. [Methodology](#Methodology)
2. [Known Limitations](#Known-Limitations)
3. [Background perspective](#Background-perspective)
4. [Collection of Sources](#Collection-of-Sources)
5. [Data codification methodology](#Data-codification-methodology)
6. [Deliberations](#Deliberations)

***

Operational Framework


<img width="1135" alt="Group 191(1)" src="https://user-images.githubusercontent.com/9198668/84612682-f2157580-aef3-11ea-83b3-b02686f95c5c.png">


The Deliverables
Mapping platform
(Use Script)


API

Research publications
This area of the project is under development.
It will encompass research done on the database with elements such a
s






[DOCUMENT IN PROGRESS - THANK YOU FOR YOUR PATIENCE]


<a href="#top">Back to top</a>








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

Transparency & Accountability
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

Data is currently restricted to the territory level and does not reflect state/province, city, or municipal level detail. This presents limitations to building a true picture of how lockdowns are being enforced in any region and is a focus of the future development of our data.

# Background perspective
Based on UDHR.
Each data point is measuring infringements of Universal Rights, International Rights, etc.


# Collection of Sources
Territory Policy
Sources Policy

## Where do we get our sources?
- Editors
- Anonymous submissions

Transparency and accountability is vital to how Project Lockdown sources data. We currently identify and collect information exclusively from official government pronouncements or executive orders, which are any official publication, statement, press release, or similar document, that is issued by an officially recognized and identifiable branch of government for a specific global territory. 

The project accepts public submissions of potential data sources via the website. Project Lockdown is also considering accepting data from a number of sources, including trusted partner organizations, consulates and embassies, and vetted media outlets, particularly in cases where we are unable to locate an official executive order. If approved, these sources will be documented and accessible for assessment of reliability.

# Data codification methodology

Non-pharmaceutical Interventions (NPIs)

We aim to identify and interpret non-pharmaceutical interventions (NPIs) that have been executed in territories around the world based on the information derived from source documents. We use an internal classification system to identify NPIs relevant to the project and currently track 35 NPIs. We are actively considering additional NPIs to track in the near future as the global situation evolves.

## Editors' Interface

Research editors search official government channels to find valid government declarations regarding the status of territories, storing this information in a project database (the Key Dates database). They also study each curated source to determine its validity for inclusion in our database based on relevance, accuracy, and verifiability, and that it was issued from an official government channel. If a source cannot be verified, the research editor conducts additional research to identify a correct or superior source.

Once source data has been verified, it is ready for codification. Junior editors analyze the sources and codify it by entering relevant NPI data into the database, including start and end dates if applicable, via our Data Entry Interface (DEI), setting up the NPIs to appear on the interactive map.

Review editors are a key measure for quality assurance, auditing the data in the DEI against the data in the Key Dates database and the actual source document. At this point, if everything is accurate, the data is verified by the review editor and will be reflected on the map in approximately 5 minutes.

# Deliberations


Data in Project Lockdown revolves around Data Entry sets. 
Each Data Entry set is composed of a number of Data Points (which in turn are composed by attributes).

Every Data Entry is publicly available to provide transparency. If a user wishes to raise a concern, they can do so by filing a Deliberation request via GitHub.
LINK

Editors may create Deliberations directly through the Data Source document.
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

