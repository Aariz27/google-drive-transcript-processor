# Video transcript -> youtube thumbnial + 3 social media posts

## Business Problem
This workflow automates the processing of transcripts stored in Google Drive, allowing users to generate compelling titles and thumbnails for YouTube videos based on the content of the transcripts. By streamlining this process, users can save time and enhance their video marketing efforts.

## How it Works
1. **Google Drive Trigger**: Monitors a specified folder in Google Drive for new folder creations. When a new folder is detected, it triggers the workflow.
2. **Search Files and Folders**: Retrieves the files and folders within the newly created folder to identify transcript files.
3. **If Node**: Checks if the file name contains the word 'transcript'. If true, it proceeds to download the file.
4. **Download File**: Downloads the identified transcript file from Google Drive.
5. **Extract from File**: Extracts the text from the downloaded file, which is assumed to be in PDF format.
6. **Edit Fields**: Prepares the extracted text for further processing by assigning it a key for later use.
7. **Clean Transcript**: Cleans the extracted transcript by removing timestamps and unnecessary spaces to produce a more readable text.
8. **Basic LLM Chain**: Uses a language model to generate a catchy title and thumbnail text based on the cleaned transcript.
9. **Google Gemini Chat Model**: Utilizes a chat model to refine the outputs from the LLM chain.
10. **Structured Output Parser**: Parses the structured output for easy access to the generated title and thumbnail text.
11. **Upload File**: Uploads the generated thumbnail back to Google Drive.
12. **Append Row in Sheet**: Appends the title, thumbnail link, and generated posts to a specified Google Sheet for tracking and further use.

## Prerequisites
- An active n8n instance.
- Google Drive API access with OAuth2 credentials set up.
- Google Sheets API access with OAuth2 credentials.
- Access to a language model API (e.g., Google Gemini, OpenAI).
- Properly configured workflow folder in Google Drive.

## Setup
1. Clone this repository or download the workflow JSON file.
2. Import the workflow into your n8n instance.
3. Set up Google Drive and Google Sheets credentials in n8n.
4. Update the folder ID in the Google Drive Trigger node to point to your desired folder.
5. Configure any other parameters as necessary for your specific use case.
6. Activate the workflow and ensure it is running to start processing transcripts automatically.
