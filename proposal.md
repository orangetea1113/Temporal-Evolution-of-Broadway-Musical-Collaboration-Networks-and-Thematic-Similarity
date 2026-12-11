# Temporal Evolution of Broadway Musical Collaboration Networks and Thematic Similarity

## 1. Topic and Problem Definition

Broadway musicals are collaborative productions involving composers, lyricists, book writers, directors, and choreographers. Through repeated collaborations, these creators form professional networks that may evolve over time and influence the development of musical theater. However, how these collaboration networks have changed historically, and whether recurring creative partnerships are associated with similarities in the themes of their productions, remain questions worth exploring.

This project aims to investigate the temporal evolution of collaboration networks among Broadway musical creators and explore the relationship between creative collaboration and thematic similarity. Using data mining techniques, including social network analysis, similarity measurement, and temporal pattern analysis, the project will identify patterns in creator relationships, examine similarities among musical productions, and investigate how these patterns vary across historical periods.

The project will use the publicly accessible [Drama Nerds Database](https://www.dramanerds.com) API to collect Broadway musical records, including production titles, years, thematic metadata, and creator credits for music, lyrics, book, direction, and choreography. Initial data exploration will assess metadata coverage and quality, including missing credits, inconsistent creator identities, duplicate records, and thematic information availability. Production year will be used to define historical periods rather than relying on potentially incomplete era labels.

## 2. Objectives

The project has three primary objectives. The specific analytical approaches will be refined based on initial data exploration and feasibility assessment.

**RQ1: How have collaboration networks among Broadway musical creators evolved over time?**

Creator collaboration networks will be constructed based on the credited creative teams of Broadway musicals. Network measures, including density, average degree, connected components, and centrality, will be used to compare network structures across historical periods. Repeated collaborations will also be analyzed to identify recurring creative partnerships and influential creators. The expected outcome is an assessment of how collaboration patterns and network structures have changed over time.

**RQ2: Are musicals with overlapping creative teams more likely to share similar themes?**

Pairs of musicals will be compared based on the overlap between their credited creators and recorded themes. Similarity measures, such as Jaccard similarity, will be used to quantify creator overlap and thematic similarity. Exploratory correlation analysis will then examine whether the two similarity measures are associated. The analysis will focus on association rather than causation.

**RQ3: How have musical themes changed over time?**

The frequency and co-occurrence of themes will be examined across historical periods to identify changes in thematic patterns and common thematic combinations. The results will provide additional context for understanding the relationship between creative collaboration and the evolution of Broadway musicals.

## 3. Expected Deliverables

The project will produce three deliverables:

1. **Reproducible software package:** A Python-based code repository covering API data collection, data cleaning, network construction, metric calculation, and thematic similarity analysis, with instructions for reproducing the results. It will provide the computational foundation for addressing all three research questions.

2. **Video Demo:** A short video demonstrating the project workflow and key findings. It will showcase the constructed collaboration networks across historical periods, changes in creator centrality and repeated partnerships, and patterns in thematic similarity and evolution. The video will provide a visual walkthrough of the analytical process and make the results addressing research questions easier to understand.

3. **Technical report:** A report documenting the research questions, data source, preprocessing decisions, analytical methods, key findings, and limitations. The report will synthesize the findings to address the three research questions and communicate the overall conclusions of the project.

## 4. Individual Contribution

As an individual project, I will be responsible for all stages of the project, including data collection, preprocessing, network analysis, thematic analysis, visualization, validation, and report writing.

The work will proceed in four stages:

1. **Data Collection and Audit:** Collect records through the API, assess metadata coverage, identify data-quality issues, establish inclusion criteria, and prepare the dataset for subsequent analysis.
2. **Core network analysis:** Expand and clean the dataset, construct collaboration networks, and compare network measures across historical periods.
3. **Thematic extension and validation:** Analyze creator and thematic similarity where data permits, and conduct robustness checks.
4. **Deliverables:** Finalize visualizations, document the code, and prepare the technical report.

The main risks are incomplete credit records, inconsistent creator identities, insufficient thematic coverage, and sparse data in certain historical periods. These risks will be addressed through transparent inclusion criteria, data-quality checks, sensitivity analyses, and aggregation of sparse periods where appropriate.
