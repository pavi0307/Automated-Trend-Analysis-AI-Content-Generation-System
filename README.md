# Automated Trending Video Idea Generator (Make.com)

## Overview
This workflow automates the process of discovering trending topics, generating structured content ideas using Google Gemini AI, storing the results in Google Sheets, and optionally sending a formatted email with the generated insights. It is built using Make.com modules integrated through RSS, AI processing, JSON parsing, Google Sheets, and Gmail.

## Features
1. Fetches live trending topics from Google Trends RSS feed.
2. Generates structured video-idea content using Google Gemini AI.
3. Produces model-compliant JSON containing:
   - Video title
   - 10-second hook
   - Video angle
   - SEO keywords
4. Parses AI-generated JSON into structured fields.
5. Stores the generated output into a Google Sheet.
6. Sends an email containing the formatted content summary.

## Architecture

### Step 1: RSS Trigger
Module: RSS - Watch New Article  
Purpose: Retrieves trending topics from Google Trends India RSS feed.  
URL: https://trends.google.com/trending/rss?geo=IN

### Step 2: Google Gemini AI – Create Completion
Module: Gemini AI - Create a Completion  
Purpose: Generates a structured JSON response containing YouTube-friendly content ideas.

### Step 3: JSON Parsing
Module: Parse JSON  
Purpose: Converts AI model output into Make.com mappable fields.

### Step 4: Google Sheets – Add Row
Module: Google Sheets - Add Row  
Purpose: Saves generated content into a spreadsheet.

### Step 5: Gmail – Send Email
Module: Gmail - Send an Email  
Purpose: Sends a formatted email summarizing the generated idea.

## Setup Instructions

### Prerequisites
- Make.com account
- Google account with Sheets and Gmail API permissions
- Gemini AI API connection
- Access to the Google Sheet

### Setup Steps
1. Import the Scenario Blueprint in Make.com.
2. Configure Google and Gemini connections.
3. Verify mappings.
4. Enable and run the scenario.

## Usage
The workflow automatically:
1. Detects new trending topics through the RSS feed.
2. Generates structured content using Gemini AI.
3. Parses the response into fields.
4. Stores them in Google Sheets.
5. Sends the summary via Gmail.

## Error Handling
- Invalid JSON from AI will cause parsing errors.
- Ensure Google Sheet access permissions.
- RSS failures may occur if feed structure changes.

## License
For personal and educational use.
