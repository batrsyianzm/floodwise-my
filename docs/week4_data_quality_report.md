# FloodWise MY

## Week 4 Data Quality and Bias Report

**Name:** Farin Batrisyia Binti Saipul Nizam\
**Matric Number:** A24AI0030\
**Section Number:** Section 4\
**Name of Lecturer:** Dr. Fiza Abdul Rahim

------------------------------------------------------------------------

## 1. Project and Data Overview

FloodWise MY is an assistant that answers Malaysian flood preparedness
questions using text from documents. It is meant to give source
citations, show the date of the data and say so when it does not have
enough evidence.

For this audit, I used the PDF pathway from Week 3. The source is
`flood_impact_2024.pdf`, titled *Laporan Khas Impak Banjir di Malaysia
2024*. My Week 3 pipeline documentation records 874 pages and 1,276,932
extracted characters.

The repository has two prepared outputs:

-   **Part B:** `data/processed/prepared_text (1).jsonl`
-   **Part C:** `data/pipeline_v1/documents/prepared_text.jsonl`

Part B has 2,441 records with six fields: `record_id`, `text`, `source`,
`source_sha256`, `processing` and `page`. Part C has four fields: `id`,
`source`, `text` and `page`.

This audit looks at **FR3** and **RAI1** from the Week 2 requirements.
FR3 says every document-based answer must include a source reference,
with the document name and the section or page. RAI1 says the system
should only make claims that the retrieved source text supports and
should abstain when the evidence is not enough.

## 2. Five-Dimension Quality Scorecard

  -----------------------------------------------------------------------
  Quality Dimension       Findings                Status
  ----------------------- ----------------------- -----------------------
  Completeness            All 2,441 Part B        Partial
                          records have non-empty  
                          text. However, every    
                          page value is null, and 
                          I have not checked      
                          whether all the         
                          required flood topics   
                          are covered.            

  Consistency             All Part B records      Pass
                          follow the documented   
                          six-field structure and 
                          no text is longer than  
                          500 characters.         

  Accuracy                The extracted text has  Not Verified
                          visible noise, such as  
                          doubled characters. I   
                          have not compared the   
                          full text against the   
                          original PDF.           

  Timeliness              The source is a 2024    Fail for live
                          report, so it cannot    information
                          show current flood      
                          warnings or river       
                          conditions. I have also 
                          not verified its update 
                          and version details.    

  Uniqueness              All 2,441 record IDs    Partial
                          are unique. After       
                          normalising whitespace, 
                          I found one duplicate   
                          pair in the text.       
  -----------------------------------------------------------------------

Overall, the dataset is structurally usable for further development but
it is weak in traceability, accuracy and freshness.

## 3. Validation Findings

I applied two validation rules specific to this project.

### V1: Record structure and content validation

Each record must:

-   Be valid JSON.
-   Contain the required fields.
-   Have a unique record ID.
-   Have non-empty source and text values.
-   Have no more than 500 characters of text.

**Result: PASS**

Part B has 2,441 valid JSON records. All of them have the six required
fields, unique IDs and non-empty text and none go over 500 characters.

I checked Part C separately because it uses a different four-field
schema. It also has 2,441 valid JSON records with unique IDs and
non-empty text.

### V2: Page-level source traceability

Each prepared record must have a valid positive page number, so any
retrieved text can be traced back to its page in the original document.

**Result: FAIL**

All 2,441 records have `page: null`. This means the current output
cannot tell us which page a retrieved passage came from. That matters
because FR3 needs a document name and a section or page for
document-based answers and the current output does not fully meet this.

## 4. Duplicate, Anomaly and Coverage Findings

After whitespace normalisation, I found one duplicate pair. That is a
small share of 2,441 records, but duplicate checking should still stay
in the data preparation process.

I also found an extraction problem in the first text record. The heading
shows `BBAAHHAAGGIIAANN 22` instead of readable text. This issue is also
noted in my Week 3 pipeline decisions. If important words are extracted
wrongly like this, retrieval could be affected.

For coverage, the pipeline currently uses one historical 2024 flood
report. It does contain Malaysian flood information, but it does not
show that it covers everything FloodWise MY users would need.

Current river levels, weather warnings and temporary relief centre
updates are not in this prepared dataset. InfoBanjir and MetMalaysia are
listed as candidate sources in my Week 3 data inventory but I have not
confirmed that they are connected to this pipeline.

## 5. Bias Assessment

Using only one historical flood report is a possible source of bias. The
dataset may focus on the locations, events and information that this one
report covers. This could make it harder for the system to answer
questions about other states, different types of floods or current
preparedness advice.

Language is another possible limitation. The source is mostly in Malay
with an English title, but I have not measured how much Bahasa Malaysia
and English content there is.

To reduce these risks, future data collection should add more approved
Malaysian sources and cover more flood topics. Evaluation questions
should also include different states, different flood situations, and
both Bahasa Malaysia and English.

## 6. Privacy, Rights and Governance

The Week 3 pipeline manifest records the SHA-256 hash of the source
file, which helps identify exactly which file was processed.

However, the source version and access rights are both recorded as not
verified. The original PDF is also not in the current GitHub repository,
so its ownership, reuse permission and exact version still need to be
confirmed.

The prepared dataset is document text, not a dataset of user
conversations. Even so, I have not completed a privacy review of the
original PDF, so I cannot say the whole document has no personal
information.

Before this dataset is used in a public-facing system, the project
should check the document's reuse conditions, look through the source
for personal information and keep a record of its version and collection
data.

## 7. Mitigation and Impact on Requirements

  -----------------------------------------------------------------------
  Finding                 Recommended mitigation  Requirement affected
  ----------------------- ----------------------- -----------------------
  All page values are     Keep the original PDF   FR3
  null                    page number during      
                          extraction and          
                          chunking.               

  Extraction noise        Check and clean the bad RAI1
                          text, and compare       
                          important passages with 
                          the original PDF.       

  Historical source       Add approved and        RAI2
                          updated sources, and    
                          record publication and  
                          collection dates.       

  Limited source coverage Add more approved       FR1, FR2
                          Malaysian flood         
                          information sources and 
                          test more flood topics. 

  Source rights not       Confirm ownership,      Responsible data
  verified                access and reuse        governance
                          conditions before       
                          public distribution.    

  Part B filename differs Use one filename        Data traceability
  from the manifest path  everywhere and update   
                          the manifest to match   
                          the committed file.     
  -----------------------------------------------------------------------

These fixes matter because FloodWise MY gives flood preparedness
information, and wrong or outdated information could mislead users.

## 8. Quality-Gate Decision

**Decision: HOLD for public-facing use.**

The prepared dataset passes the basic structure and content check. But
it has no page-level traceability, the extracted text has visible noise,
and the source version and reuse rights are still unverified.

It can still be used for offline development and testing, as long as
these limitations are clearly documented. It should not be the evidence
base for a public-facing flood information assistant until the
traceability, extraction quality and source governance issues are fixed.

The next steps are to add page-level metadata, check the extracted text
against the original PDF, confirm the source permissions, and add
suitable updated Malaysian flood information sources.
