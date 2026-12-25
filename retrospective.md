# Retrospective: ISS Tracker

## First version (May 2025)

### What Went Well
- Successfully integrated real-time ISS data using a public API.
- Used AWS services in a cohesive, serverless architecture.
- Kept everything in the free tier.

### What Could Be Improved
- Add front-end authentication for private usage.
- Include historical chart of ISS paths.

### Next Steps
- Implement alerting when ISS is overhead using SNS or SES.
- Explore animated orbit path feature using historical data.

## Current version (December 2026)

### What Changed
- The browser now calculates the position from the published orbit, so the Lambda function and API Gateway are no longer needed.
- The orbit is drawn ahead of the station as well as behind it, which was on the original list of next steps.

### Why
- The first version's position source had drifted thousands of miles from the real station, and its trail service had stopped working.
- Fewer moving parts means less to break unnoticed.
