# Presentation Notes

*Use this template to organize your 10-minute presentation. The executive personas and evaluation tools will reference these notes.*

## Slide-by-Slide Notes

### Slide 1: Title / Introduction (~30 seconds)Executive Message: Value Depends on Trusted Data
- [Hello everyone. Today I will present my executive briefing on AI-augmented analytics for an OpenBlue-related chilled water plant context.
The main message of this presentation is simple: AI can accelerate analysis, but the value of AI depends on trusted data. In my earlier data exploration assignment, I worked with a chilled water plant dataset and used AI to help identify patterns, possible KPIs, and data quality issues. The AI was useful, but it was not enough by itself.
For a company like Johnson Controls, this matters because OpenBlue and smart building services depend on operational data. If the data is incomplete, poorly labeled, or missing context, then AI-generated insights may sound confident but still be unreliable.
So the key point is not that AI is bad. The key point is that AI needs clean, contextualized, and validated data. Human review is still necessary before using AI insights for executive decisions.
]

### Slide 2: Business Problem (~1.5 minutes)— JCI and OpenBlue: The Business Context
- [To understand why this matters, we need to connect the dataset analysis to Johnson Controls’ business context.
The JCI case study describes the company’s shift from a traditional building technology and equipment company toward digital, sustainability-focused smart building services. OpenBlue is central to this transformation. It uses AI and machine learning to support continuous performance benchmarking, building optimization, digital twins, predictive maintenance, and smarter building operations.
This is not only a technical change. It is also a business model change. JCI is moving toward outcome-based and “as-a-service” models, where customers increasingly care about measurable outcomes such as energy performance, operational efficiency, sustainability, and building health.
That creates a stronger need for reliable operational data. If JCI wants to support performance-based services, then the data behind those services must be accurate enough to support decisions. This is where my dataset findings become important.

### Slide 3: Chilled Water Plant: Dataset Findings
- [In my Assignment 2 analysis, I examined a chilled water plant dataset with about 46,751 rows and 20 columns. The dataset represented time-series operational data, but it also had several data quality problems.
First, there were export artifact columns, such as “Unnamed” columns. These are not meaningful operational variables; they usually come from formatting or export problems. If they are not recognized, they can confuse indexing or time alignment.
Second, there were missing operational values. This matters because missing values can distort performance metrics, especially if they are ignored or treated incorrectly.
Third, the metadata was not clear. Some column names were long and difficult to interpret, and the dataset did not include clear unit information. Without units, it is difficult to know whether values represent energy, temperature, flow, or another operational measure.
Finally, the dataset mixed multiple subsystems, such as chillers, pumps, cooling towers, and weather data. Without clear grouping, it becomes harder to isolate which part of the system is driving performance problems.
So the dataset was useful, but it needed cleaning, metadata clarification, and contextual review before it could support reliable analysis.

### Slide 4: AI Capabilities and Contextual Blind Spots
- [This slide shows the difference between what AI helped with and what it missed.
On the positive side, AI was useful for quickly summarizing the dataset and suggesting possible KPIs. For example, it identified general issues such as missing values and suggested metrics like system efficiency and energy consumption trends. This is where AI can save time: it can quickly scan a large dataset and generate useful starting points.
However, the human review found problems that AI missed or underemphasized. The AI did not properly identify the “Unnamed” export artifact columns as a key structural issue. It also did not question the missing unit information or the mixed subsystem structure.
This is important because these are not just small formatting issues. They affect interpretation. If an AI tool focuses mainly on numerical patterns, it may overlook whether the data is structured correctly, whether the units are clear, or whether the system components are properly grouped.
The lesson is that AI is useful for acceleration, but not sufficient for validation. Human judgment is needed to understand the structure and context of operational data.

### Slide 5: IExecutive Implications for Outcome-Based Services
- [The executive implication is that data quality problems can become management risks when they are connected to outcome-based services.
If data structure is poor or if values are missing, calculated performance metrics can be distorted. For example, system efficiency may look better or worse than it actually is, depending on how missing values are handled.
If AI insights are not validated, they could mislead decisions related to energy optimization. In an OpenBlue-related context, this matters because operational analytics are used to support performance improvement, predictive maintenance, and sustainability goals.
Outcome-based services increase the importance of precise and reliable analytics. When a company promises customers better building performance, the quality of the data behind those promises becomes more important.
So my point is not that this dataset proves a problem in OpenBlue itself. It does not. Instead, it shows a broader lesson: before AI-generated metrics are used for executive or operational decisions, the data must be checked, cleaned, and interpreted carefully.

### Slide 6: Recommendations for Data Governance
- [Based on this analysis, I have four recommendations.
First, check data quality before applying AI. This means identifying missing values, export artifacts, and structural problems before relying on AI-generated conclusions.
Second, standardize metadata. Units, column names, and subsystem labels should be clear. This makes it easier for both humans and AI tools to interpret the data correctly.
Third, keep human review in the decision process. AI can generate useful insights, but engineers, managers, or analysts still need to validate whether those insights make sense in the real operational context.
Fourth, use AI as a support tool, not as a replacement for judgment. AI can help summarize, suggest KPIs, and identify patterns, but it should not be treated as the final authority.
For JCI leadership, the takeaway is that AI creates value when it is paired with trusted data governance and accountable human oversight.

### Slide 7: Reflection
- [Finally, I want to reflect on the process of using NotebookLM to create this presentation.
NotebookLM was helpful because it organized my sources quickly. It connected my Assignment 2 dataset findings to the JCI/OpenBlue case and helped create an executive-level slide structure. In that sense, it substituted for some time-consuming work, such as summarizing sources and organizing the first draft.
However, it did not remove the need for judgment. One important example was the phrase “increase service revenues by up to 10-times.” At first, this sounded like a proven financial result. After checking the case, I realized that it was actually based on a CEO projection about how connected equipment and added services could increase the service revenue multiple over time. So I revised the wording and treated it as a future possibility, not a guaranteed outcome.
I also clarified that my work did not test OpenBlue’s proprietary AI system. My work used a chilled water plant dataset to examine AI-supported analytics in an OpenBlue-related context. That distinction matters because overstating the scope would make the presentation less accurate.
The main lesson for me is accountability. AI helped me produce the work faster, but I am still responsible for the final accuracy, tone, and fairness of the presentation. Source grounding is useful, but it does not automatically prevent overclaiming. I had to check the claims, soften unsupported language, and revise visuals that could be misleading.
So my final conclusion is this: AI is valuable, but only when humans remain responsible for verifying the evidence and the message.
]
### Slide 8: Closing sentence
- [Time: ~10 seconds
Thank you. I am happy to answer any questions about the dataset findings, the OpenBlue connection, or the way I revised the AI-generated presentation.
]
