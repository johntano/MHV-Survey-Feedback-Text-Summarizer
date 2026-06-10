# **Text Summarizer for Written Survey Feedback**

# Background

The VA's patient portal site, My HealtheVet (MHV), offers veterans 24/7 access to anything related to the healthcare they receive from the VA. During their time on the site, a random sample of users are asked to complete a short survey about their experience. We take this feedback and report to our customer any interesting findings to measure the success of MHV while identifying potential risks or opportunities.

The survey is distributed by ForeSee, a third-party vendor. The survey questions can be organized into six site elements: Satisfaction, Look & Feel, Navigation, Site Information, Site Performance, & Task Process. The survey asks open-ended questions regarding whether Veterans have any suggestions for improving the site, and responses are recorded via textbox.

# Problem

The VA collects approximately 6,000 survey responses per month with most containing written responses from Veterans to the question "What is your main improvement for this site?". The large amount of raw text is too much for the small data analytics team to process and the insights gathered from this data is invaluable as its crucial for identifying key pain points for users, drafting new requirements for new site improvements, and gaining a deeper level of insight regarding overall user satisfaction. This project solves this issue by introducing a tool that can read and summarize raw text feedback using extractive summarization. With the deployment of this tool, the VA was now capable of gathering summaries in the form of five bullet points within seconds of receiving the latest batch of data.

(This project was done before the public release of ChatGPT, where I had to devise my own text summarization tool.)

# How It Works
The user of this program downloads a csv extract from ForeSee of the latest survey data. The filepath of the file must be defined in the program to read it and the program will only read the data. Since the data table is always structured as the columns representing the survey questions and rows corresponding to individual surveys, the program will select the column containing the question "What is your main improvement for this site?". With this, the program will read every response and create a word frequency list. Then, it will score every sentence based on how many of the most frequently used words it contains as it measures the relevance of the feedback. This score is crucial as we are looking for sentences that is representative of user sentiment as a whole. This technique is called extractive text summarization, as we are extracting parts of text to form our summary. With every sentence scored, we can pull the top scored sentences (usually around 10) which represent feedback most represenative of our sample. We can also filter the sentences by product line, which is done by filtering for related words.
