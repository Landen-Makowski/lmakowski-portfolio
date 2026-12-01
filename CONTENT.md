# Landen Makowski | Portfolio Content

## Website Identity

Name: Landen Makowski

Tagline: Criminal Justice | Open-Source Intelligence | Threat Assessment

Website Purpose:
My personal portfolio showcasing my academic background, technical interests, and investigative experience through selected projects and OSINT case studies.

---

## Homepage

### About Me

I am a Criminal Justice and Information Science student at Michigan State University with interests in open source intelligence (OSINT), cybersecurity, and intelligence analysis.

This portfolio documents my academic and technical development while showcasing projects that demonstrate investigative research, problem-solving, and analytical skills.

My interests center on understanding how publicly available information can be collected, analyzed, and transformed into useful intelligence.

Through academic coursework, internship experience, and independent OSINT challenges, I have developed an interest in digital investigations, geolocation, cyber threat intelligence, and information verification.

I am particularly interested in applying these skills to intelligence and security-related work in both the private and public sectors.

### Skills and Areas of Interest

- Open-source intelligence (OSINT) (What is OSINT Link)
- Cyber threat intelligence
- Digital investigations
- Geolocation and image analysis
- Information verification and cross-referencing
- Intelligence research and reporting
- Risk Analysis and Threat Assessment

---

## Financial Intelligence Investigation

### Challenge Overview

This challenge involved investigating a suspected ransomware-related cryptocurrency transaction using a provided packet capture (PCAP).

The objective was to identify the receiving Bitcoin wallet address shared by the threat actors and determine which sending wallet transferred approximately 350.21 BTC to that address.

Using network analysis and publicly available blockchain records, I worked to identify both wallets, trace the transaction, and verify the cryptocurrency amount.

**Image:** Challenge description screenshot.

### Step 1: Examining the Network Traffic

I began by examining the provided PCAP file using a publicly available PCAP analysis tool.

The goal was to locate relevant information within the captured network traffic. By reviewing the extracted artifacts and word cloud, I identified cryptocurrency-related information that could serve as a starting point for further investigation.

**Image:** PCAP word cloud showing relevant extracted artifacts.

### Step 2: Investigating the Bitcoin Transaction

After identifying the relevant Bitcoin address, I used a public blockchain explorer to investigate its associated transaction history.

Blockchain explorers provide access to publicly recorded transactions, allowing analysts to examine transaction inputs, outputs, timestamps, and cryptocurrency amounts.

I examined the receiving wallet's transaction history to locate the transfer of approximately 350.21 BTC. From there, I traced the transaction backward to identify the sending wallet responsible for transferring the funds.

**Image:** Blockchain explorer showing the sending wallet, receiving wallet, and transaction amount.

### Step 3: Verifying the Financial Information

Once both wallet addresses were identified, I examined the blockchain transaction details to verify that the transfer matched the amount specified in the challenge.

The blockchain record showed a transfer of 350.21271578 BTC, approximately 350.21 BTC.

I compared the transaction amount and associated wallet addresses against the original challenge information to confirm that I had identified the relevant transaction.

### Investigation Results

The investigation identified the following Bitcoin wallets:

**Receiving Wallet:**

14Q5xgBHAkWxDVrnHautcm4PPGmy5cfw6b

**Sending Wallet:**

bc1q3hzthu4dygxsusjymkmpe8sldpq2wuhzqy2ecv

**Verified Transaction Amount:**

350.21271578 BTC (approximately 350.21 BTC)

The blockchain records established the relationship between the sending and receiving wallets and showed the subsequent movement of funds from the receiving address.

### Key Takeaway

This challenge demonstrated how network forensics and open-source financial intelligence can complement one another.

By extracting relevant artifacts from network traffic and examining publicly accessible blockchain records, I was able to identify both sides of a cryptocurrency transaction and turn raw technical data into a structured financial intelligence finding.

It also reinforced the importance of verifying information across multiple sources rather than relying on a single piece of evidence.

---

## OSINT Missing Persons Case Analysis
### Case Overview
This project examined the disappearance of Trevor Deely, a 22-year-old man who went missing in Dublin, Ireland, on December 8, 2000.

Using publicly available information, I reconstructed his final known movements and examined the available CCTV footage, geographic locations, media reporting, and other open-source information related to the case.

The goal was not to claim a solution to the disappearance. Instead, the project focused on organizing the available information, identifying gaps in the known timeline, and demonstrating how OSINT methods can be applied to a real unresolved case.

Investigation Resources:
The investigation relied entirely on publicly available information and open-source research techniques.

Public CCTV footage
Google Earth and mapping tools
Historical imagery
Official police information
News archives
Public forums and case discussions

### Step 1: Mapping the Known Locations
I began by identifying the major locations connected to Trevor's final known movements. These included his workplace, the venues he visited during the evening, his apartment, and the location of his final confirmed CCTV sighting.

Mapping these locations helped establish the geographic context of the case and made it easier to compare the known timeline against the route he appeared to be taking through Dublin.

### Step 2: Reconstructing the Timeline
Using public reporting and available CCTV footage, I created a structured timeline of Trevor's final known movements.

After leaving a nightclub at approximately 3:25 a.m., Trevor returned to his workplace on Wilton Terrace. CCTV footage shows him arriving at the gate shortly after 3:35 a.m. and entering the building. He left approximately 27 minutes later and continued walking through the area.

Shortly after leaving work, Trevor placed a call to a childhood friend. He was later captured by another CCTV camera at approximately 4:14 a.m. walking in the direction of his apartment. This became his last confirmed sighting.

### Step 3: Analyzing the Workplace CCTV
One of the most significant portions of the available footage shows an unidentified man near the entrance to Trevor's workplace.

I reviewed the timing and movement of both individuals across the available camera angles. The footage shows Trevor passing the individual, later arriving at the gate, and briefly occupying the same area before Trevor entered the building.

The available footage does not establish the unidentified man's involvement in Trevor's disappearance. For this analysis, the footage was treated as an unresolved point of interest rather than evidence of responsibility.

### Step 4: Mapping Trevor's Final Known Route
I then mapped the route between Trevor's workplace and his final confirmed CCTV location.

This helped visualize the portion of his journey that can be supported by publicly available evidence and highlighted the point at which the confirmed timeline ends.

### Step 5: Reviewing the Final CCTV Sighting
The final confirmed CCTV footage shows Trevor walking past the former AIB bank near Baggot Street Bridge and Haddington Road at approximately 4:14 a.m.

Approximately thirty seconds later, another individual dressed in dark clothing was recorded walking in the same direction. Public reporting later indicated that this second individual was identified and investigators were satisfied that he was not connected to Trevor's disappearance.

### Step 6: Examining Alternative Routes
One question raised during the analysis was whether Trevor intended to travel directly home after his final CCTV sighting.

A publicly discussed possibility was that he may have continued toward a nearby 24-hour shop before returning to his apartment. Mapping this potential route showed that his last confirmed direction of travel was compatible with more than one possible destination.

This did not establish where Trevor went after the final CCTV footage. Instead, it demonstrated why the available geographic information alone cannot determine his destination.

Investigative Questions:
The reconstruction raised several questions that could not be resolved using publicly available information.

What happened after Trevor left the area covered by the final publicly available CCTV camera?
Did additional CCTV systems exist along his possible routes?
What destination was Trevor actually traveling toward after his final confirmed sighting?
Could environmental conditions, traffic, or the nearby canal have played a role in his disappearance?
Could additional historical imagery or newly recovered records provide information that was unavailable at the time?
Investigation Limits:
This case demonstrated an important limitation of open-source intelligence: publicly available information can help organize and verify known evidence, but it cannot always fill gaps where evidence does not exist.

Much of the CCTV footage from the area was no longer available, and the publicly accessible material does not establish what happened after Trevor's final confirmed sighting.

As a result, this project should be viewed as an OSINT-based reconstruction of the known timeline rather than an attempt to identify a definitive explanation for the disappearance.

### Key Takeaway
This project demonstrated how OSINT techniques can be applied to an unresolved real-world case without overstating what the available evidence can support.

By combining CCTV analysis, geolocation, route mapping, public records, and media reporting, I was able to create a structured reconstruction of Trevor Deely's final known movements and identify areas where the public timeline remains incomplete.

Most importantly, the investigation reinforced the importance of separating verified information from speculation and being willing to conclude that the available evidence is insufficient to answer a question.

## From Visual Clues to Confirmation: Geolocating a Security Facility
### Challenge Overview
This challenge provided a single photograph of a location that appeared to be part of a military or security facility. The objective was to determine the exact GPS coordinates of where the photograph was taken, along with the correct city and country.

Solving the challenge required identifying visual clues in the original image, searching for related imagery across public sources, and comparing permanent physical features of the site across ground-level and satellite imagery.

Investigation Resources:
The investigation relied entirely on publicly available sources and visual comparison techniques.

Google reverse image search
TikTok
YouTube
Google Maps and satellite imagery
Visual feature comparison

### Step 1: Examining the Original Image
I began by examining the original photograph for environmental and structural features that could help narrow the location. Several details stood out, including tropical vegetation, a black paved driveway, a gated entrance, a green structure beside the road, red-roofed buildings, and a communications tower in the background.

None of these features independently identified the location, but together they provided useful visual references that could later be compared against imagery from other sources.

### Step 2: Reverse Image Search and TikTok Pivot
I then used Google reverse image search with the original photograph. This search eventually led to a TikTok video showing a location with several similarities to the challenge image.

The black paved path, vegetation, architecture, and landscaping closely resembled the environment visible in the original photograph. The TikTok content became the major turning point in the investigation because it connected the visual environment to the Jakarta Centre for Law Enforcement Cooperation, commonly abbreviated as JCLEC, in Semarang, Indonesia.

### Step 3: Corroborating the Location with YouTube
Identifying JCLEC established a strong candidate location, but I still needed to determine whether the exact area shown in the challenge photograph could be found within the facility.

I located a YouTube video showing vehicles arriving at the center. The video provided another ground-level perspective of the facility and showed the same entrance area from a different angle.

Of particular importance was the ramp and roadway near the entrance. These physical features closely matched the structures visible in the original challenge image and provided an independent source that further supported JCLEC as the correct location.

### Step 4: Matching Physical Features
With the facility identified, I compared the original challenge photograph with publicly available map and satellite imagery. Instead of relying only on general similarities, I focused on permanent physical features that could be matched between the different perspectives.

The most useful features were the large red-roofed building, the smaller structure and ramp beside the roadway, the gated entrance, and the orientation of the road itself. Their relative positions matched the layout visible from above.

### Step 5: Determining the Exact Coordinates
Once the ground-level imagery and satellite view were aligned, I focused on the specific roadway position where the original photograph would have been taken. The matching ramp, gate, building orientation, and surrounding structures allowed the location to be narrowed to the entrance area of JCLEC.

Comparing these features with the map location produced the final coordinates:

-7.01981, 110.40844

Investigation Results
Facility
Jakarta Centre for Law Enforcement Cooperation (JCLEC)

City and Country
Semarang, Indonesia

GPS Coordinates
-7.01981, 110.40844

Accepted Flag
OSINT{-7.01981, 110.40844 — Semarang_Indonesia}

### Key Takeaway
This investigation demonstrated the value of combining multiple forms of open-source imagery during a geolocation investigation. No single clue in the original photograph immediately revealed the exact location.

Reverse image searching produced the initial lead, TikTok helped identify the facility, YouTube provided an independent ground-level perspective, and satellite imagery allowed the physical layout to be matched and the exact coordinates to be determined.

The challenge reinforced the importance of pivoting between platforms and verifying a possible location through multiple independent visual sources before reaching a final conclusion.

---

## Contact

Email: placeholder

LinkedIn: placeholder

---

## Footer

Copyright 2026 Landen Makowski