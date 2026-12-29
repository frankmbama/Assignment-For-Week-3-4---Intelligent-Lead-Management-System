# Assignment-For-Week-3-4---Intelligent-Lead-Management-System
**How the workflow works**

Leads arrive through a Webhook (from the website form) or a Manual Trigger that loads six test leads. A Map Lead Fields node standardises the data from either source. It trims names, lowercases emails, and converts budgets written as "₦35,000,000" or "₦120m" into plain numbers.

An IF node checks that each lead has a name, an email or phone number, a budget above zero and an enquiry message. Leads that fail go to a separate branch (bonus). There, a node records exactly which fields are missing and saves the lead to an "Incomplete Leads" sheet for follow up, so it never enters the main pipeline.

Completed leads go to a Switch node that routes them by budget:

below ₦20 million: Low
₦20 million to ₦50 million: Medium
above ₦50 million: High

Each branch tags the lead with its tier, assigned team and priority, then the branches rejoin.

An AI Agent powered by Google Gemini reads the enquiry. It returns the enquiry type, property type, bedrooms, buyer intent, a summary and a recommended next step. A structured output parser keeps its answers in a fixed format.

A Prepare Sheet Row node maps data from earlier nodes into sheet columns. It combines the lead details from Combine Leads with the AI's output, and the row is appended to the "Successful Leads" sheet. A final IF node checks the tier, and High budget leads trigger an HTML email to the sales team.

Error handling and debugging

The AI Agent has an error output. If the AI fails or returns invalid data, a fallback node marks the lead "Needs manual review", so it is still saved rather than lost. During testing I used each node's input and output panels to trace data between steps. I fixed issues such as expressions pointing to nodes that had not run on that path, and sheet headers that did not match the column mapping.

link to the google sheet https://docs.google.com/spreadsheets/d/1hVOAbD-T2GEVxZ0qs3OMdJdWm6itu9rrRgVBkAPKBHM/edit?usp=sharing
